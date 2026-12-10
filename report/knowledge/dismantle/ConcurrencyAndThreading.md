# 多线程架构、队列传递与并发依赖详解

> 返回：[端到端数据流总览](./DataFlowOverview.md) ｜ [旧项目拆解导航](./README.md) ｜ 相关专题：[视觉采集、检测与跟踪链路](./VisionAndTrackingPipeline.md) ｜ [上下位机串口接口协议](./SerialInterfaceProtocol.md)
>
> **路径约定**：未加前缀的路径均相对于 `dart_vision_jia/`。

本文聚焦 `bin/vision` 单进程内的全部线程、并行执行关系、跨线程队列与消息机制、共享数据及其同步/等待边界，并逐项核实源码中存在的并发风险。

---

## 一、全部线程全景与职责表

**【已确认事实】** 程序启动后，进程内同时运行 **4 个常驻线程**（当 `config.yaml` 中 `recorder.enable = true` 时为 **5 个**）：

| 线程名 / 成员 | 创建位置 | 入口函数 | 核心工作内容 | 阻塞/等待点 | 退出判定与回收 |
|---|---|---|---|---|---|
| **主线程** | 进程入口 | `main()`（`src/main.cpp:163`） | 配置加载、模块初始化、主循环跟踪（`KalmanTracker`）、目标选择、串口发包触发、可选 GUI/叠加、日志记录与全局清理 | `result_q.pop(res, 10)`（最多阻塞 10 ms）；GUI 开启时含 `cv::waitKey(1)` | 检查 `app_running`；循环结束后依次停/回收全部工作线程 |
| **`cam_thread`** | `src/main.cpp:273` | `camera_thread_fn()`（`src/main.cpp:132`） | 持续调用 `HikCamera::read()` 从 USB3 相机取帧、转 BGR、`clone()`、打时间戳并推入 `frame_q` | `MV_CC_GetImageBuffer(..., 1000)`（最长 1000 ms）；断线重连时 `sleep(1000ms)` + 无限重试枚举 | 检查 `app_running`；主线程调用 `cam_thread.join()`（`src/main.cpp:404`） |
| **`det_thread`** | `src/main.cpp:274-275` | `detect_thread_fn()`（`src/main.cpp:144`） | 从 `frame_q` 取帧、执行 HSV 掩码分割与轮廓矩提取、原地画候选框，封装 `ResultPacket` 推入 `result_q` | `frame_q.pop(pkt, 5)`（最长阻塞 5 ms） | 检查 `app_running`；`frame_q.stop()` 唤醒后由主线程 `join()`（`src/main.cpp:405`） |
| **`SerialDriver::io_thread_`** | `src/serial_driver.hpp:76` | `SerialDriver::run_io()`（`src/serial_driver.hpp:118`） | 打开并重连串口、运行 Boost.Asio 事件循环 `io_.run()`：异步接收下位机数据并执行上层回调 `cb_`、消费 `write_queue_` 异步发送 8B 帧 | `io_.run()`（由 `io_service::work` 保活）；串口未打开时 `sleep(500ms)`，断开重建间隔 `sleep(200ms)` | 检查 `SerialDriver::running_`；`serial.stop()` 关串口、释放 `work_`、`io_.stop()` 后 `join()` |
| **`Recorder::writer_thread_`**（可选） | `utils/recorder.hpp:40`（仅 `enable=true`） | `Recorder::writeLoop()`（`utils/recorder.hpp:68`） | 从内部队列 `rec_q_` 取出缩放后的叠加帧，懒打开 `.avi` 并调用 `cv::VideoWriter::write()` 写盘 | `rec_q_->pop(frame, 500)`（最长阻塞 500 ms） | 检查 `rec_q_->running()`；`recorder.stop()` 调用 `rec_q_->stop()` 唤醒并 `join()` |

> **排除项说明（已定义但未运行的线程）**：`src/hik.hpp:59, 62-70, 109-134, 247` 中定义了 `HikCamera::daemon_thread_` 与 `run_loop()`/`hik_capture_loop()`，但 `start()` 第 59 行已将其注释，**运行时不会创建该线程**。另外 `web.py` / `dist/web/web` 是独立 Python 进程，不属本进程线程。

---

## 二、线程并行关系与数据依赖图

4~5 个线程在进入主循环后**全部并发运行**，构成“三级流水线 + 双向异步串口 + 可选异步写盘”的协作拓扑：

```mermaid
flowchart LR
    subgraph P1["并行线程 1: cam_thread"]
        C1["HikCamera::read()<br/>阻塞等待 SDK 缓冲 (<=1000ms)"]
        C2["clone() + timestamp"]
        C1 --> C2
    end

    Q1[("frame_q<br/>ThreadSafeQueue&lt;FramePacket&gt;<br/>max_size=2, 满丢旧帧<br/>mutex + cond_var")]

    subgraph P2["并行线程 2: det_thread"]
        D1["frame_q.pop(5ms)"]
        D2["Detect::detect()<br/>读取全局 lowH..highV"]
        D1 --> D2
    end

    Q2[("result_q<br/>ThreadSafeQueue&lt;ResultPacket&gt;<br/>max_size=1, 满丢旧帧<br/>mutex + cond_var")]

    subgraph P0["并行线程 0: main() 主线程"]
        M1["result_q.pop(10ms)<br/>正常 / 超时双分支"]
        M2["KalmanTracker::update()<br/>+ selectOutput(run_mode)"]
        M3["打包 SendDartCmdData<br/>serial.write()"]
        M4["GUI imshow + handleKey<br/>(写全局 lowH..highV)"]
        M5["recorder.push()<br/>跳帧 + resize(0.5)"]
        M1 --> M2 --> M3
        M2 -. "仅正常分支" .-> M4
        M2 -. "仅正常分支且开启录像" .-> M5
    end

    subgraph P3["并行线程 3: SerialDriver::io_thread_"]
        S_Q[("io_.post 任务队列<br/>-> write_queue_ (无界 deque)")]
        S_TX["do_write() -> async_write"]
        S_RX["start_read() -> async_read_some<br/>同步执行 cb_(buf)"]
        S_Q --> S_TX
    end

    subgraph P4["并行线程 4 (可选): Recorder::writer_thread_"]
        R_Q[("rec_q_<br/>ThreadSafeQueue&lt;cv::Mat&gt;<br/>max_size=2, 满丢旧帧")]
        R_W["rec_q_->pop(500ms)<br/>-> VideoWriter::write()"]
        R_Q --> R_W
    end

    C2 -- "push" --> Q1 -- "pop" --> D1
    D2 -- "push" --> Q2 -- "pop" --> M1
    M3 -- "io_.post (线程安全投递)" --> S_Q
    M5 -- "push" --> R_Q
    S_RX -. "无锁跨线程写!<br/>改 run_mode / tracks_.clear()" .-> M2
    M4 -. "无锁跨线程写!<br/>改全局 HSV 阈值" .-> D2
```

### 数据依赖与节奏耦合分析

1. **上游 → 下游单向流控（以最新帧优先）**：
   - `cam_thread`（目标 200 FPS）→ `frame_q(2)` → `det_thread` → `result_q(1)` → `main()`。
   - 生产者**永不阻塞等待消费者**：队列满时直接丢弃最旧帧（见下文第三节），确保低延迟实时性，防止视觉积压。
2. **主线程的 10 ms 兜底节拍**：
   - 当检测正常出帧时，主线程被 `result_q` 的 `cv_.notify_one()` 立即唤醒，随检测节奏运行（最高约 200 Hz）。
   - 当相机掉帧、重连或检测耗时超过 10 ms 时，`result_q.pop(res, 10)` 超时返回 `false`，主线程**不等检测结果**，立刻以空检测 `{}` 推进一步 EKF 预测并继续发串口（约 100 Hz 兜底），使下位机不断流。
3. **串口收发的非对称耦合**：
   - **发送方向（安全解耦）**：主线程调用 `serial.write()` 仅通过 `io_.post()` 将 `std::vector<uint8_t>` 投递给 `io_thread_`，主线程不会被串口 I/O 阻塞。
   - **接收方向（强耦合且无同步）**：下位机发来模式切换帧时，`cb_` 直接在 `io_thread_` 上下文修改主线程正在使用的 `run_mode` 和 `tracker`，构成严重数据依赖与竞态。
4. **录像写盘解耦**：
   - 磁盘编码（`VideoWriter::write`）移至 `writer_thread_`，但 `cv::resize(frame, small, ..., 0.5, 0.5)` 和 `small.clone()` 是在**主线程**的 `recorder.push()` 中同步执行的（`utils/recorder.hpp:47-53`）。

---

## 三、线程间传递机制与队列内容剖析

### 3.1 `ThreadSafeQueue<T>` 实现机制（`src/thread_safe_queue.hpp:10-54`）

程序内全部 3 条显式队列（`frame_q`、`result_q`、`rec_q_`）均复用同一个模板类 `ThreadSafeQueue<T>`，其同步原语为 `std::mutex mutex_` + `std::condition_variable cv_` + `std::atomic<bool> running_{true}`：

```cpp
// src/thread_safe_queue.hpp:15-34
void push(T item) {
    std::lock_guard<std::mutex> lock(mutex_);
    if (queue_.size() >= max_size_) {
        queue_.pop(); // 队满时丢弃最旧元素（FIFO 头部）
    }
    queue_.push(std::move(item));
    cv_.notify_one();
}

bool pop(T& item, int timeout_ms) {
    std::unique_lock<std::mutex> lock(mutex_);
    if (queue_.empty()) {
        if (!running_) return false;
        cv_.wait_for(lock, std::chrono::milliseconds(timeout_ms));
        if (queue_.empty()) return false;
    }
    item = std::move(queue_.front());
    queue_.pop();
    return true;
}
```

- **注意细节 1（虚假唤醒）**：`cv_.wait_for` 未传谓词（predicate），若发生虚假唤醒且队列仍空，会提前返回 `false`；对于 `det_thread`（继续循环）影响极小，对于主线程可能提前触发一次超时分支。
- **注意细节 2（退出排空语义）**：`pop()` 先判断 `if (queue_.empty())`，只有队列为空且 `!running_` 时才立即返回 `false`；若队列中还有残余元素，停止前仍可能被取走 1 个。

### 3.2 四条跨线程通道承载的实际数据对比

| 通道名称 | 生产线程 → 消费线程 | 容器与容量 | 实际存放的数据结构与字段 | 内存拷贝语义 |
|---|---|---|---|---|
| **`frame_q`** | `cam_thread` → `det_thread` | `ThreadSafeQueue<FramePacket>`，容量 `2` | `FramePacket`（`src/main.cpp:51-54`）：`cv::Mat frame`（BGR `CV_8UC3`）+ `steady_clock::time_point timestamp` | 入队前在 `cam_thread` 已 `src.clone()` 深拷贝，入队/出队移动 `cv::Mat` 引用计数头 |
| **`result_q`** | `det_thread` → `main` | `ThreadSafeQueue<ResultPacket>`，容量 `1` | `ResultPacket`（`src/main.cpp:56-61`）：`std::vector<GreenLight> lights`、`cv::Mat annotated_frame`（已画蓝框绿点）、`cv::Mat mask`（仅 GUI 开启时非空）、`timestamp` | `lights` 移动转移；`annotated_frame` 继承 `pkt.frame` 缓冲区；`mask` 共享 `detect.last_mask_` 当帧克隆的缓冲区（下一帧 `last_mask_ = mask.clone()` 重新分配，不覆盖旧数据） |
| **`rec_q_`** | `main` → `writer_thread_` | `ThreadSafeQueue<cv::Mat>`，容量 `2` | 经 `0.5x` 缩放（若 `scale < 1.0`）且带全部叠加绘制的 BGR `cv::Mat` | 入队前执行 `small.clone()`（或 `frame.clone()`）深拷贝，与主线程完全隔离 |
| **`io_.post` / `write_queue_`** | `main` → `io_thread_` | `boost::asio::io_service` 任务队列 → `std::deque<std::vector<uint8_t>>`（**无容量上限**） | 每次发送的 8 字节 `std::vector<uint8_t>`（即 `SendDartCmdData` 字节镜像）+ `uint64_t gen` | `io_.post` 拷贝 lambda 内的 `vector`；`do_write()` 再次拷贝队首 `auto data = write_queue_.front()` 以保活异步缓冲（`src/serial_driver.hpp:206`） |

---

## 四、共享状态、同步边界与并发风险清单

以下逐项列出跨线程共享的全部变量与对象，明确区分**已同步**与**存在并发缺陷**的部分：

### 4.1 已妥善同步的共享状态

- **`std::atomic<bool> app_running { true }`**（`src/main.cpp:63-67`）：由 `SIGINT`/`SIGTERM` 信号处理函数置 `false`，主线程、`cam_thread`、`det_thread` 读取。
- **`SerialDriver::running_`** 与 **`generation_`**（`src/serial_driver.hpp:241-242`）：均为 `std::atomic`；`generation_` 用于隔离断线重连前后投递到 `io_` 的旧读写回调（`if (gen != generation_) return;`）。
- **`SerialDriver::write_queue_`**（`src/serial_driver.hpp:239`）：虽然是普通 `std::deque`，但所有读写操作都通过 `io_.post()` 与回调串行限制在单线程 `io_thread_` 中执行，**本身无并发写冲突**（但无长度上限，串口长期打不开时 `io_.post` 会持续堆积 lambda）。

### 4.2 串口回调无锁修改 `run_mode` 与 `tracker`（高危并发缺陷 F1）

```cpp
// src/main.cpp:253-271 — 该 lambda 在 SerialDriver::io_thread_ 中执行！
serial.start([&](const std::vector<uint8_t>& data) {
    // ...
    switch (frame.target) {
        case ReceiveFrame::TARGET_DEFAULT:
            run_mode = "default";        tracker.setTargetMode("fixed"); break;
        case ReceiveFrame::TARGET_BASE_FIXED:
            run_mode = "base_fixed";     tracker.setTargetMode("fixed"); break;
        case ReceiveFrame::TARGET_BASE_RAND:
            run_mode = "base_rand";      tracker.setTargetMode("random_fixed"); break;
        case ReceiveFrame::TARGET_BASE_RAND_MOVE:
            run_mode = "base_rand_move"; tracker.setTargetMode("random_moving"); break;
        case ReceiveFrame::TARGET_BASE_END_MOVE:
            run_mode = "base_end_move";  tracker.setTargetMode("end_moving"); break;
    }
});
```

- **冲突双方**：`SerialDriver::io_thread_`（写） vs `main` 线程（读/写）。
- **竞态对象 1 — `std::string run_mode`**：`io_thread_` 对 `std::string` 赋值（可能触发堆重分配），同时 `main` 线程在 `selectOutput()`（`src/main.cpp:201`）比较 `run_mode == "default"`，构成 C++ 未定义行为（UB）。
- **竞态对象 2 — `KalmanTracker tracker`**：当 `preset != last_preset_` 时，`tracker.setTargetMode()`（`src/tracker.hpp:104-112`）直接执行 `tracks_.clear()` 并修改 `enable_auto_reset_`、`enable_auto_maneuver_`、`target_mode_`、`next_id_` 等字段；若主线程恰好正在执行 `tracker.update()`（遍历 `tracks_` 调用 `t.ekf->predict()` / `update()`）或 `selectOutput()` / `bestTrackInfo()`，会直接引发迭代器失效、空指针/悬垂指针解引用导致段错误崩溃。
- **注**：若仅在 `TARGET_DEFAULT` 与 `TARGET_BASE_FIXED` 间切换，因两者都映射到 `"fixed"`，`setTargetMode` 会提前 `return` 不清 `tracks_`，但 `run_mode` 的 `std::string` 读写竞态依然存在。

### 4.3 GUI 调参时全局 HSV 阈值无锁读写（中危并发缺陷）

- **冲突双方**：`main` 线程（`cv::waitKey(1)` 分发 `onTrackbar` 回调或按 `'r'` 调用 `detect.resetHSV()`，`src/detect.hpp:18-28, 301-315`、`src/main.cpp:85-90`） vs `det_thread`（`Detect::preprocess()` 读取全局 `int lowH, highH, lowS, highS, lowV, highV`，`src/detect.hpp:15-17, 206-207`）。
- **影响**：无头比赛模式（`enable_gui = false`）下不会触发；仅在开启 GUI 拖动滑动条或按 `'r'` 重置时发生跨线程非原子读写（可能导致某一帧读取到部分更新的 HSV 组合，从标准语义上属数据竞争）。

### 4.4 退出等待与阻塞盲区

观察退出清理序列（`src/main.cpp:397-410`）：
1. 正常运行时收到 `SIGINT`/`SIGTERM`：`app_running` 变 `false` → 主循环最多等待 `result_q.pop(res, 10)` 10 ms 后退出 → `runlog.save()` → `recorder.stop()` → `frame_q.stop()` + `result_q.stop()` → `cam_thread.join()` → `det_thread.join()` → `serial.stop()` → `camera.stop()`。
2. **退出阻塞隐患**：
   - `cam_thread` 正在 `MV_CC_GetImageBuffer(..., 1000)` 等待时，主线程 `cam_thread.join()` 最长可能等待 1 秒。
   - 更关键的是：若程序启动时未连接目标相机，主线程阻塞在 `camera.init()` → `initialize_camera()` 的 `while (running_)` 循环（`src/hik.hpp:178-238`）；或者运行中相机掉线导致 `cam_thread` 进入 `HikCamera::restart()` → `initialize_camera()`。因为信号处理函数只改 `app_running`，**不改 `HikCamera::running_`**（`camera.stop()` 要等到 `cam_thread.join()` 之后才被调用！），此时 `SIGINT` 无法打断重试循环，`cam_thread.join()` 会永久死等。
   - `Recorder::writer_thread_` 在收到 `rec_q_->stop()` 时会被 `cv_.notify_all()` 立即唤醒退出，但队列中若恰有最后 1 帧未写出，会在退出前完成该帧写入。
