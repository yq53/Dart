# 旧项目端到端数据流与运行逻辑总览（`dart_vision_jia`）

> 返回：[旧项目拆解导航](./README.md) ｜ [共享知识库索引](../README.md) ｜ [report 入口](../../README.md)
>
> **专题详解**：[视觉采集、检测与跟踪链路](./VisionAndTrackingPipeline.md) ｜ [多线程与并发依赖](./ConcurrencyAndThreading.md) ｜ [上下位机串口接口协议](./SerialInterfaceProtocol.md)
>
> **路径约定**：文中未加前缀的源码路径均相对于工作区 `dart_vision_jia/`；所有分析基于 `main@8c41e7c` 静态源码阅读，未改动原工程代码或执行编译运行。

---

## 一、核心结论与阅读导航

本组文档（Phase 1.2）聚焦：**一帧原始海康图像进入 `bin/vision` 后，如何经各模块与线程转换并最终通过串口发往下位机，以及下位机回传数据如何反向控制上位机？**

**端到端主干概要（【已确认事实】）**：`cam_thread` 从海康 USB3 相机同步取图并转为 BGR `cv::Mat`，打包为 `FramePacket` 入队 `frame_q`（容量 2）；`det_thread` 做 HSV 阈值分割与轮廓矩过滤，原地画框并打包 `ResultPacket`（含 `vector<GreenLight>`）入队 `result_q`（容量 1）；主线程以 10 ms 超时消费 `result_q`（超时以空检测推进预测），驱动 6D EKF + 匈牙利跟踪器 `KalmanTracker`，按 `run_mode` 选最左或最右已确认目标的 `center.x` 归一化至 `[-1, 1]` 并叠加 `serial_offset`，打包为 **8B `SendDartCmdData`** 经 Boost.Asio 异步发送；同时串口线程接收 **2B `ReceiveFrame`**，无锁切换 `run_mode` 与跟踪模式。

**推荐阅读路径**：先通读本文档掌握全局，再按需查阅三篇专题详解：
1. 图像采集、HSV 检测、6D EKF 跟踪、目标选择与旁路 → [VisionAndTrackingPipeline.md](./VisionAndTrackingPipeline.md)
2. 4~5 线程并行关系、有界队列、共享状态与竞态风险 → [ConcurrencyAndThreading.md](./ConcurrencyAndThreading.md)
3. 8B 发送帧、2B 接收帧、坐标系单位与 Boost.Asio 重连 → [SerialInterfaceProtocol.md](./SerialInterfaceProtocol.md)

---

## 二、总体端到端数据流图

下图严格依据 `src/main.cpp`、`src/hik.hpp`、`src/detect.hpp`、`src/tracker.hpp`、`src/serial_driver.hpp`、`utils/recorder.hpp`、`utils/logger.hpp` 实际代码绘制，不虚构源码中不存在的环节：

```mermaid
flowchart TD
    subgraph S0["外部输入与配置"]
        CFG["config.yaml<br/>YAML::LoadFile"]
        CAM_HW["海康 USB3 工业相机<br/>MV_FRAME_OUT (Bayer8/Mono8/RGB8)"]
        MCU_RX["下位机 UART 输入<br/>/dev/ttyACM0 (115200 8N1)"]
    end

    subgraph T1["线程 1：cam_thread (camera_thread_fn)"]
        HIK_READ["HikCamera::read()<br/>MV_CC_GetImageBuffer(1000ms)<br/>cvtColor -> CV_8UC3 (BGR)"]
        PKT_F["封装 FramePacket<br/>frame=src.clone(), timestamp=now()"]
        HIK_READ --> PKT_F
    end

    Q1["ThreadSafeQueue&lt;FramePacket&gt; frame_q<br/>容量=2，满时丢弃最旧帧"]

    subgraph T2["线程 2：det_thread (detect_thread_fn)"]
        PRE["Detect::preprocess()<br/>BGR -> HSV -> cv::inRange -> mask<br/>(ROI 因 config.yaml:23 拼写失效)"]
        DET["Detect::detect()<br/>findContours + moments 面积/长宽比过滤<br/>生成 vector&lt;GreenLight&gt; + 原地画蓝框绿点"]
        PKT_R["封装 ResultPacket<br/>lights, annotated_frame, mask, timestamp"]
        PRE --> DET --> PKT_R
    end

    Q2["ThreadSafeQueue&lt;ResultPacket&gt; result_q<br/>容量=1，满时丢弃最旧帧"]

    subgraph T0["主线程：main() 控制循环"]
        POP{"result_q.pop(res, 10ms)"}
        BR_TO["超时分支 (10ms 无新帧)<br/>runlog.inc(result_timeouts)<br/>tracker.update({}, dt, 0)<br/>使用 last_w 归一化"]
        BR_OK["正常分支 (取得 ResultPacket)<br/>runlog.inc(control_frames)<br/>更新 FPS -> recorder.setPipelineFPS<br/>tracker.update(res.lights, dt, w)"]
        TRK["KalmanTracker 内部状态<br/>vector&lt;Track&gt; (6D EKF + 状态机)<br/>predictAll -> 匈牙利匹配 -> EKF update -> 生命周期"]
        SEL["selectOutput(best)<br/>run_mode=='default' -> pickLeftmost<br/>其余模式 -> pickRightmost"]
        NORM{"是否选中 CONFIRMED 目标?"}
        PACK_OK["cx_norm = clamp(cx/w*2-1 + serial_offset, -1, 1)<br/>SendDartCmdData{cx_norm, sum}<br/>正常分支原地画红框黄点"]
        PACK_ZERO["SendDartCmdData{0.0f, 0}<br/>无 valid 标志位"]
        OVL["可选叠加与旁路 (仅正常分支)<br/>bestTrackInfo + drawStatus<br/>GUI imshow / recorder.push"]

        POP -- "false (超时)" --> BR_TO --> TRK
        POP -- "true (有结果)" --> BR_OK --> TRK
        TRK --> SEL --> NORM
        NORM -- "true" --> PACK_OK
        NORM -- "false" --> PACK_ZERO
        BR_OK -. "画完目标框后" .-> OVL
    end

    subgraph T3["线程 3：SerialDriver::io_thread_ (run_io)"]
        ASIO_TX["io_.post -> write_queue_<br/>do_write() -> async_write"]
        ASIO_RX["start_read() -> async_read_some<br/>cb_(buf): 校验长度>=2 且 head==0xAA"]
    end

    subgraph T4["线程 4 (可选)：Recorder::writer_thread_"]
        REC_Q["rec_q_ (容量=2, 缩放0.5倍)"] --> REC_W["cv::VideoWriter (MJPG .avi)"]
    end

    subgraph S_OUT["外部输出与落盘"]
        MCU_TX["下位机 UART 输出<br/>8B SendDartCmdData"]
        DISK_VID["data/video/YYYYmmdd_HHMMSS.avi"]
        DISK_LOG["data/log/YYYYmmdd_HHMMSS.log (退出时)"]
    end

    CFG -. "初始化注入" .-> T1 & T2 & T0 & T3 & T4
    CAM_HW --> HIK_READ
    PKT_F --> Q1 --> PRE
    PKT_R --> Q2 --> POP
    PACK_OK & PACK_ZERO -- "to_vector() -> serial.write()" --> ASIO_TX --> MCU_TX
    MCU_RX --> ASIO_RX
    ASIO_RX -. "无锁直接修改 run_mode<br/>与 tracker.setTargetMode()" .-> TRK
    ASIO_RX -. "无锁修改 run_mode" .-> SEL
    OVL -. "recorder.enabled()" .-> REC_Q
    REC_W --> DISK_VID
    T0 -. "退出 save()" .-> DISK_LOG
```

---

## 三、全链路数据形态演变总表

| 阶段 | 线程 | 输入类型 | 核心处理与源码位置 | 输出类型与关键字段 | 下游消费者 |
|---|---|---|---|---|---|
| **1. 相机取图** | `cam_thread` | `MV_FRAME_OUT`（`pBufAddr`, `nWidth`, `nHeight`, `enPixelType`） | `HikCamera::read()`（`src/hik.hpp:84-107`）转 BGR 并释放 SDK 缓冲；`camera_thread_fn` `clone()` + 打时间戳（`src/main.cpp:132-142`） | `FramePacket`：`cv::Mat frame`（BGR `CV_8UC3`）、`steady_clock::time_point timestamp` | `frame_q(2)` → `det_thread` |
| **2. 图像预处理** | `det_thread` | `FramePacket.frame`（BGR） | `Detect::preprocess()`（`src/detect.hpp:183-215`）：`BGR2HSV` + `inRange`（全局 `lowH..highV`）；ROI 因 `config.yaml:23` 失效 | `cv::Mat mask`（`CV_8UC1`，0/255） | 同线程 `Detect::detect()` |
| **3. 候选提取** | `det_thread` | `mask` + `cv::Mat& frame` | `Detect::detect()`（`src/detect.hpp:232-275`）：`findContours` → `moments` 面积与 `[0.6, 1.4]` 长宽比过滤 → 原地画蓝框绿点 | `ResultPacket`：`vector<GreenLight> lights`（`score=area`, `bbox`, `center`）、`annotated_frame`、`mask`、`timestamp` | `result_q(1)` → `main` |
| **4. 跟踪更新** | `main` | 正常：`res.lights`+`dt`；超时：`{}`+`dt` | `KalmanTracker::update()`（`src/tracker.hpp:116-133`）：平滑 `Q/R` → EKF 预测 → 马氏门控 + 匈牙利匹配 → EKF 更新 → 状态机 | `tracks_`（每条 `Track` 含 6D `x_pred=[cx,cy,vx,vy,w,h]^T`、`P`、`hits`/`misses`/`age`、`history`） | `selectOutput()` / `bestTrackInfo()` |
| **5. 选择与归一化** | `main` | `tracks_` 中 `CONFIRMED` 轨迹 | `selectOutput()`（`src/main.cpp:200-203`）：`default` 选最左，其余选最右；`clamp(cx/w*2-1 + serial_offset, -1, 1)` | `GreenLight best`（`score` 变为极值 `x`）→ `float cx_norm ∈ [-1, 1]`（无目标为 `0.0f`） | 串口打包 + 红框黄点绘制 |
| **6. 串口发送** | `main` → `io_thread_` | `cx_norm`（或 `0.0f`） | `SendDartCmdData::calc_sum()`（`src/main.cpp:22-32`）→ `to_vector()` → `serial.write()` `io_.post` → `async_write` | 8B 字节流：`[0..3]` `float diff_center_norm` + `[4..7]` `uint32_t sum` | `/dev/ttyACM0` → 下位机 |
| **7. 下位机反馈** | `io_thread_` → 共享态 | `read_buf_` 单次 `n` 字节 | `start_read()` 回调 `cb_`（`src/main.cpp:253-271`）：`size>=2`、`from_vector<ReceiveFrame>`、`head==0xAA`、`switch(target)` | 更新 `run_mode` 并调 `tracker.setTargetMode(preset)`（模式变化时清空 `tracks_`） | 无锁影响主线程 `tracker` 与 `selectOutput` |
| **8. 旁路输出** | `main` → `writer_thread_` | 正常分支 `annotated_frame`/`mask` | `drawStatus()` 叠加（`src/main.cpp:358-394`）→ `imshow` / `recorder.push()`（跳帧 + 0.5x 缩放入 `rec_q_`）；退出 `runlog.save()` | GUI 窗口、`data/video/*.avi`、`data/log/*.log` | 调试与赛后回放 |

---

## 四、启动、主循环与退出核心调用链

程序所有业务模块均以 Header-Only 形式汇总到 `src/main.cpp`（单一编译单元组合根）。以下时序图展示从 `main()` 启动、稳态数据流转到 `SIGINT`/`SIGTERM` 退出的关键函数调用衔接：

```mermaid
sequenceDiagram
    participant M as main() 主线程
    participant C as cam_thread (HikCamera)
    participant D as det_thread (Detect)
    participant S as io_thread_ (SerialDriver)
    participant R as writer_thread_ (Recorder)

    Note over M: 1. 初始化阶段 (main.cpp:164-275)
    M->>M: signal(SIGINT/SIGTERM) + LoadFile("config.yaml") + headless判定
    M->>M: 构造 Detect / HikCamera / SerialDriver / KalmanTracker / Recorder / RunLogger
    M->>M: 创建 frame_q(2), result_q(1)
    M->>C: camera.init() [阻塞枚举SN] -> camera.start()
    M->>R: recorder.init() [启动 writer_thread_]
    M->>S: serial.start(cb_) [启动 io_thread_]
    M->>C: 启动 cam_thread
    M->>D: 启动 det_thread

    Note over M,R: 2. 稳态并行阶段 (while app_running)
    par 相机采集
        C->>C: camera.read() -> clone() + timestamp
        C->>D: frame_q.push(FramePacket)
    and 视觉检测
        D->>D: frame_q.pop(5ms) -> detect.detect(pkt.frame)
        D->>M: result_q.push(ResultPacket)
    and 主控跟踪与发送
        M->>M: result_q.pop(10ms) [正常或超时分支]
        M->>M: tracker.update(...) -> selectOutput(best)
        M->>M: 算 cx_norm -> SendDartCmdData.calc_sum() -> to_vector()
        M->>S: serial.write() [io_.post 到 write_queue_]
        S->>S: do_write() -> boost::asio::async_write()
        opt 正常分支且启用 GUI/录像
            M->>M: bestTrackInfo() + drawStatus() + imshow()
            M->>R: recorder.push(annotated_frame) -> rec_q_.push()
            R->>R: rec_q_.pop(500ms) -> writer_.write()
        end
    and 下位机串口接收
        S->>S: async_read_some -> cb_(buf)
        S-->>M: [无锁写] run_mode & tracker.setTargetMode()
    end

    Note over M,R: 3. 退出清理阶段 (main.cpp:397-410)
    M->>M: app_running=false -> runlog.save()
    M->>R: recorder.stop() [rec_q_.stop + join]
    M->>M: frame_q.stop() + result_q.stop()
    M->>C: cam_thread.join()
    M->>D: det_thread.join()
    M->>S: serial.stop() [cancel/close + io_.stop + join]
    M->>C: camera.stop() [StopGrabbing/Close/Destroy]
```

**关键衔接说明（`src/main.cpp:249-275, 397-410`）**：
- **先开外设后起线程**：主线程先同步完成 `camera.init()`（若未接相机或 SN 不匹配会在此处无限重试，见 `src/hik.hpp:178-238`），再依次启动录像线程、串口线程、相机线程和检测线程。
- **退出顺序合理但有盲区**：退出时先停队列并 `join` 业务线程，最后才停止串口和相机，避免线程访问已销毁句柄；但若程序卡在 `camera.init()` 或 `camera.restart()` 内部，信号处理仅置 `app_running = false`，**不会修改 `HikCamera::running_`**，导致无法靠 `SIGINT` 优雅退出。

---

## 五、关键工程发现汇总

### 5.1 已确认的异常与逻辑缺陷（基于源码事实）

| 编号 | 所在位置 | 核心问题与影响 | 详解 |
|---|---|---|---|
| **F1** | `src/main.cpp:253-271` | 串口回调在 `io_thread_` 无锁写 `run_mode` 并调 `tracker.setTargetMode()`（清 `tracks_`），存在数据竞争与崩溃风险 | [并发 4.2](./ConcurrencyAndThreading.md#42-串口回调无锁修改-run_mode-与-tracker高危并发缺陷-f1) |
| **F2** | `src/tracker.hpp:124-127, 395-416` | `detections.empty()` 时仅 `misses++` 未清零 `hits`，致 `CONFIRMED ↔ LOST` 隔帧抖动、串口在预测值与 `0` 间交替 | [跟踪 3.4](./VisionAndTrackingPipeline.md#34-已确认的两个跟踪器深层逻辑缺陷) |
| **F3** | `src/tracker.hpp:305-334` | 建新轨迹未检验 `cost[i][j] < INF_COST`，单目标跳变被配成 `INF_COST` 却不新建 `TENTATIVE`，阻塞 `auto_reset` | [跟踪 3.4](./VisionAndTrackingPipeline.md#34-已确认的两个跟踪器深层逻辑缺陷) |
| **F4** | `src/main.cpp:22-32, 303-307, 352-356` | `SendDartCmdData` 无帧头/帧尾与 `valid` 位，“无目标”与“目标居中 `cx_norm==0`”发送完全相同的 8B 全零帧 | [串口 2.3](./SerialInterfaceProtocol.md#23-无目标发送策略与语义歧义异常点-f4) |
| **F5** | `src/serial_driver.hpp:177-199` + `src/main.cpp:253-258` | 接收侧直接解析 `async_read_some` 原始分片，无缓冲与重组：1B 半包丢弃，多帧粘包仅解前 2B | [串口 3.3](./SerialInterfaceProtocol.md#33-分帧粘包半包边界与异常行为异常点-f5) |
| **F6** | `config.yaml:23, 34, 63-65` | `·  roi:` 致 ROI 失效；`tracker.mode` 未传给跟踪器；`auto_maneuver` 未读取；`max_area` 与 `D_threshold` 未参与过滤 | [检测二](./VisionAndTrackingPipeline.md#二阶段-2图像预处理与绿灯候选提取) |
| **F7** | `src/hik.hpp:91-95, 146, 154` | `pBufAddr` 固定按单通道 `CV_8U` 包装（`RGB8_Packed` 会断言失败）；`stop`/`restart` 误传 `&camera_handle_` 给销毁接口 | [采集 1.3](./VisionAndTrackingPipeline.md#13-已确认的相机采集异常与遗留代码) |
| **F8** | `src/main.cpp:200-203, 368-383` | 串口与红框用 `selectOutput()`（最左/右），HUD 与轨迹线用 `bestTrackInfo()`（命中率最高），多目标时显示与发送可能错位 | [选择 4.1](./VisionAndTrackingPipeline.md#41-三种目标选择策略对照) |

### 5.2 已定义但当前未使用的结构、字段与模块

- **字段**：`GreenLight::radius`（`src/type.hpp:8`）全程未读写；`cy_norm`（`src/main.cpp:345`）仅用于 HUD，不发串口。
- **函数/线程**：`HikCamera::run_loop()`、`hik_capture_loop()`、`frames_`、`daemon_thread_`（`src/hik.hpp:59-70,109-134,241-247`）；`Detect` 中 `neon_diff_threshold_bgr()` 及注释的通道差分路径（`src/detect.hpp:52-150,186-202`）；`KalmanTracker::bestTrack()`、`setMode()`、`tracks()`；`ThreadSafeQueue::clear()`。
- **外围/三方**：`KalmanHyLib` 其余 4 个头文件；`test/asio.cpp` 旧串口 API；`web.py` 对应的 `/dev/shm/debug_frame`。

### 5.3 合理推断

- **左右挑选意图**：`TARGET_DEFAULT`（前哨站）走 `pickLeftmost`，其余 4 个基地模式走 `pickRightmost`，推测用于区分视野内多盏绿灯，具体几何对应待核实。
- **持续发包意图**：正常与超时双分支均发 `SendDartCmdData`，推测下位机需要 100~200 Hz 持续伺服流或心跳。

---

## 六、待确认问题清单（需向学长 / 电控核实）

| 类别 | 待确认问题 | 源码线索 |
|---|---|---|
| **TX 同步与字节序** | 无帧头的 8B `SendDartCmdData` 在下位机如何定帧（USB 包边界 / IDLE 中断）？是否同为小端序？ | `src/main.cpp:22-32`、`src/serial_driver.hpp:208` |
| **全零帧语义** | 收到 `0.0f, sum=0` 时，下位机如何区分无目标与居中？默认保持不动还是回中？ | `src/main.cpp:303-307, 352-356` |
| **符号与偏置** | `cx_norm > 0` 对应 Yaw 左转还是右转？`serial_offset: 0.1` 是机械偏心标定还是临时修正？ | `src/main.cpp:295-298, 341-344`、`config.yaml:56` |
| **RX 频率与灯位** | 下位机 2B `ReceiveFrame` 是切模式时单发还是周期重发？最左/最右分别对应哪盏灯？ | `src/main.cpp:34-49, 200-203, 253-271` |
| **相机固化参数** | 相机内部保存的分辨率、像素格式与镜头 FOV 是什么？实测是否达到 200 FPS？ | `src/hik.hpp:30-52, 76-96`、`config.yaml:1-5` |

---

## 七、建议优先阅读的源码路线

1. **`src/main.cpp`（22–63、132–161、249–395 行）**：4 个数据包结构体、采集/检测线程、串口回调与主循环双分支。
2. **`src/thread_safe_queue.hpp`（10–54 行）**：满丢旧帧与超时唤醒机制。
3. **`src/serial_driver.hpp`（17–29、99–230 行）**：字节打包、`io_.post` 异步写队列与 `generation_` 重连。
4. **`src/hik.hpp`（76–107、168–240 行）** & **`src/detect.hpp`（153–275 行）**：取图转换、HSV 分割与轮廓矩过滤。
5. **`src/tracker.hpp`（14–65、104–218、241–464 行）**：6D EKF、马氏门控、匈牙利匹配与状态机（核对 F2/F3）。
6. **`utils/recorder.hpp`（31–89 行）** & **`utils/logger.hpp`（14–66 行）**：异步录像与摘要日志。
