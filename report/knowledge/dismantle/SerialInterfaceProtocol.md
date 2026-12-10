# 上下位机串口通信协议与双向闭环详解

> 返回：[端到端数据流总览](./DataFlowOverview.md) ｜ [旧项目拆解导航](./README.md) ｜ 相关专题：[视觉采集、检测与跟踪链路](./VisionAndTrackingPipeline.md) ｜ [多线程与并发依赖](./ConcurrencyAndThreading.md)
>
> **路径约定**：未加前缀的路径均相对于 `dart_vision_jia/`。

本文追踪整条数据链的终点（上位机 → 下位机）以及反向控制闭环（下位机 → 上位机），精确到结构体字节布局、计算公式、坐标系、打包与异步发送函数，并严格区分**实际运行使用**与**仅定义未使用/已废弃**的接口。

---

## 一、串口物理参数与 Boost.Asio 驱动状态机

### 1.1 串口配置参数（`config.yaml:6-10`、`src/serial_driver.hpp:33-52, 148-153`）

| 参数 | 当前值 | 来源 | 说明 |
|---|---|---|---|
| 设备节点 `device_name` | `/dev/ttyACM0` | `config.yaml:7` | USB CDC 虚拟串口（通常对应 STM32 USB VCP） |
| 波特率 `baud_rate` | `115200` | `config.yaml:8` | 注：USB CDC 下虚拟波特率通常不限制实际 USB 吞吐 |
| 数据位 `char_size` | `8` | `config.yaml:9` | `8` bits |
| 校验位 `parity` | `none` | **代码硬编码**（`src/serial_driver.hpp:36-37`） | 未从 YAML 读取 |
| 停止位 `stop_bits` | `one` | **代码硬编码**（`src/serial_driver.hpp:38-39`） | 未从 YAML 读取 |
| 流控 `flow_control` | `none` | **代码硬编码**（`src/serial_driver.hpp:40-41`） | 未从 YAML 读取 |
| 读缓冲大小 `read_buf_size` | `4096`（字节） | `config.yaml:10` | `read_buf_` 预分配大小 |

### 1.2 `SerialDriver` 断线重连与 `generation_` 代际隔离机制

`SerialDriver` 基于 Boost 1.58 兼容的 `boost::asio::io_service`（配 `io_service::work` 保活），由 `io_thread_` 运行 `run_io()` 循环实现自动重连（`src/serial_driver.hpp:118-230`）：

```mermaid
flowchart TD
    S0["run_io() 进入 while(running_)"] --> S1{"open_port()<br/>打开 /dev/ttyACM0<br/>设置 115200 8N1"}
    S1 -- "失败" --> S2["sleep(500ms)"] --> S0
    S1 -- "成功" --> S3["gen = ++generation_<br/>clear_buffers()<br/>start_read(gen)"]
    S3 --> S4["io_.run() 阻塞处理读写事件<br/>- async_read_some -> cb_(buf)<br/>- io_.post -> write_queue_ -> async_write"]
    S4 -- "读/写错误触发 io_.stop()<br/>或外部调用 serial.stop()" --> S5["io_.reset()<br/>close_port() [清空 write_queue_]<br/>sleep(200ms)"]
    S5 --> S0
```

- **`generation_` 的作用**：每次重新打开串口时递增 `generation_`。所有 `io_.post` 写入任务、`async_read_some` 与 `async_write` 回调都捕获发起时的 `gen`；一旦发生断线重连，旧回调检查 `gen != generation_` 后直接丢弃，防止旧会话污染新打开的串口。
- **未打开时的队列堆积隐患**：在 `open_port()` 持续失败期间，`io_.run()` 尚未运行，但主线程仍以 100~200 Hz 调用 `serial.write()` → `io_.post(...)`（携带旧 `generation_ == 0`），这些未执行的闭包会持续堆积在 `io_service` 内部队列中，直到某次成功打开串口进入 `io_.run()` 时才被逐个判断 `gen != generation_` 丢弃。

---

## 二、上位机 → 下位机：实际发送的数据与完整调用链

### 2.1 发送数据结构 `SendDartCmdData`（`src/main.cpp:22-32`）

```cpp
// src/main.cpp:22-32
struct SendDartCmdData {
    float diff_center_norm = 0;
    uint32_t sum;

    void calc_sum() {
        sum = 0;
        for (uint8_t i = 0; i < 4; ++i) {
            sum += reinterpret_cast<const uint8_t*>(this)[i];
        }
    }
} __attribute__((packed));
```

**逐字节协议布局（固定 8 字节，无帧头、无帧尾、无有效标志位）**：

| 字节偏移 | 长度 | 字段名 | C++ 类型 | 取值范围 / 计算方式 | 单位与坐标系 |
|---|---|---|---|---|---|
| `0..3` | 4 B | `diff_center_norm` | `float`（IEEE 754 单精度，主机字节序，x86-64/ARM Linux 下为小端序） | 有 `CONFIRMED` 目标时：`clamp(best.center.x / w * 2.0f - 1.0f + serial_offset, -1.0f, 1.0f)`；无目标时：`0.0f` | **无量纲归一化水平偏差**：`-1.0` = 图像最左端，`0.0` = 图像水平中心，`+1.0` = 图像最右端（叠加 `serial_offset = +0.1` 后右移） |
| `4..7` | 4 B | `sum` | `uint32_t`（主机字节序，小端序） | `diff_center_norm` 4 个原始字节的无符号累加和（理论范围 `0 .. 1020`） | 简单字节和校验（非 CRC） |

> **关键确认**：
> - 仅发送**水平方向**偏差 `diff_center_norm`；垂直偏差 `cy_norm`（`src/main.cpp:345`）**不发送**。
> - `diff_center_norm` 来自跟踪器选出目标的 **EKF 滤波/预测状态 `x_pred[0]`**（经 `selectOutput` → `pickLeftmost`/`pickRightmost` 填到 `best.center.x`），而非原始单帧检测质心。
> - `serial_offset` 来自 `config.yaml:56`（当前配置 `0.1`，注释 `正=右偏, 负=左偏, [-1,1]`）。

### 2.2 打包与异步发送调用链

无论主循环处于**正常分支**（`src/main.cpp:337-356`）还是 **10 ms 超时分支**（`src/main.cpp:293-307`），每一轮循环都会完整执行以下发送链：

1. **计算并填充结构体**（`main` 线程）：
   - 选中目标时：算 `cx_norm` → 叠 `serial_offset` → 限幅 `[-1.0f, 1.0f]` → 赋给 `send.diff_center_norm` → 调 `send.calc_sum()`。
   - 未选中目标时：默认构造 `SendDartCmdData send`（`diff_center_norm = 0.0f`）→ 调 `send.calc_sum()`（得到 `sum = 0`）。
2. **POD 序列化为字节数组**（`main` 线程）：
   - 调用 `to_vector(send)`（`src/serial_driver.hpp:24-29`）：分配 `std::vector<uint8_t>(8)`，通过 `std::memcpy(packet.data(), &data, 8)` 原样拷贝内存字节（不做大小端转换）。
3. **跨线程投递到写队列**（`main` → `io_thread_`）：
   - 调用 `serial.write(to_vector(send))`（`src/serial_driver.hpp:99-115`）。
   - 读取当前 `generation_`，调用 `io_.post(...)` 将写任务投递给 `io_thread_` 后立即返回 `true`。
4. **实际异步串口写出**（`io_thread_`）：
   - `io_.run()` 执行投递闭包：核对 `gen == generation_`，将 8 字节向量压入 `write_queue_`；若此前队列为空，触发 `do_write(gen)`（`src/serial_driver.hpp:202-230`）。
   - `do_write(gen)` 拷贝队首 `data` 后调用 `boost::asio::async_write(port_, boost::asio::buffer(data), ...)` 将 8 字节写入 `/dev/ttyACM0`；发送完成后 `write_queue_.pop_front()`，若队列非空则链式触发下一次 `do_write(gen)`。
- **发送频率**：视觉正常出帧时随检测帧率发送（最高约 200 Hz）；检测超时无新帧时约每 10 ms 发送一次（约 100 Hz）。

### 2.3 无目标发送策略与语义歧义（异常点 F4）

- **【已确认事实】** 未跟踪到 `CONFIRMED` 目标时，上位机发送的 8 字节恒为 `00 00 00 00 00 00 00 00`（`diff_center_norm = 0.0f, sum = 0`）。
- **语义歧义**：当目标恰好锁定在画面校准中心（即 `best.center.x / w * 2 - 1 + serial_offset == 0.0f`）时，发送的同样是 `00 00 00 00 00 00 00 00`。仅凭上位机发出的字节，**下位机无法区分“已完美对准中心”和“根本没看到目标”**。
- **叠加风险**：结合 [跟踪专题 F2](./VisionAndTrackingPipeline.md#34-已确认的两个跟踪器深层逻辑缺陷)，丢目标后若处于空检测帧，跟踪器在 `CONFIRMED ↔ LOST` 间隔帧抖动，串口会在“预测 `cx_norm`”与“全零帧”之间逐帧交替发送。

---

## 三、下位机 → 上位机：接收数据与反馈控制闭环

### 3.1 接收数据结构 `ReceiveFrame`（`src/main.cpp:34-49`）

```cpp
// src/main.cpp:34-49
struct ReceiveFrame {
    enum TargetType : uint8_t {
        TARGET_DEFAULT = 0, // 瞄前哨站
        TARGET_BASE_FIXED = 1,
        TARGET_BASE_RAND = 2,
        TARGET_BASE_RAND_MOVE = 3,
        TARGET_BASE_END_MOVE = 4
    };

    uint8_t head {};
    TargetType target {};

    bool valid() const {
        return head == 0xAA;
    }
} __attribute__((packed));
```

**逐字节协议布局（固定 2 字节，无校验和、无帧尾）**：
- Byte `0`：`head`（`uint8_t`），固定帧头 `0xAA`。
- Byte `1`：`target`（`uint8_t` 枚举 `TargetType`），取值 `0..4`。

### 3.2 接收链路与对上位机处理的影响矩阵

接收路径：`SerialDriver::start_read(gen)`（`src/serial_driver.hpp:177-200`）→ `port_.async_read_some(buffer(read_buf_), ...)` → 收到 `n > 0` 字节后构造 `std::vector<uint8_t> buf(read_buf_.begin(), read_buf_.begin() + n)` → 同步调用 `cb_(buf)`（`src/main.cpp:253-271`）→ 检查 `data.size() >= 2` → `from_vector<ReceiveFrame>(data)` `memcpy` 前 2 字节 → 检查 `frame.valid()`（`head == 0xAA`）→ `switch (frame.target)`。

下位机传回的每个 `TargetType` 对上位机 **两处核心行为**（目标左右挑选 + 跟踪器预设）的具体影响如下：

| `target` 值 | 枚举名 | 写入 `run_mode` | `selectOutput()` 挑选策略 | 传入 `tracker.setTargetMode()` 预设 | `enable_auto_reset_` | `enable_auto_maneuver_` | 切换后初始 `TrackerMode` | 若预设与上次不同是否清空 `tracks_` |
|---|---|---|---|---|---|---|---|---|
| `0` | `TARGET_DEFAULT`（注释：瞄前哨站） | `"default"` | **`pickLeftmost`**（最左） | `"fixed"` | `false` | `false` | `STATIONARY` | 是（从非 `"fixed"` 切入时） |
| `1` | `TARGET_BASE_FIXED` | `"base_fixed"` | **`pickRightmost`**（最右） | `"fixed"` | `false` | `false` | `STATIONARY` | 否（若上次已是 `0`，因同为 `"fixed"` 直接 `return`） |
| `2` | `TARGET_BASE_RAND` | `"base_rand"` | **`pickRightmost`**（最右） | `"random_fixed"` | **`true`** | `false` | `STATIONARY` | 是 |
| `3` | `TARGET_BASE_RAND_MOVE` | `"base_rand_move"` | **`pickRightmost`**（最右） | `"random_moving"` | **`true`** | **`true`** | **`MOVING`** | 是 |
| `4` | `TARGET_BASE_END_MOVE` | `"base_end_move"` | **`pickRightmost`**（最右） | `"end_moving"` | **`true`** | **`true`** | **`MOVING`** | 是 |
| `>= 5` | 未定义值 | 无变化 | 无变化 | 不调用 | 无变化 | 无变化 | 无变化 | 否 |

> **细微行为提示**：
> - 上位机刚启动时，`KalmanTracker` 默认预设为 `"fixed"`（`src/tracker.hpp:91, 511`）。因此**只有在下位机发来 `2`、`3` 或 `4` 之后**，`auto_reset` 和 `auto_maneuver` 才会真正启用；如果不接下位机或下位机只发 `0`/`1`，程序永远停留在关闭两项高级特性的静止模式。
> - `TARGET_DEFAULT (0)` 与 `TARGET_BASE_FIXED (1)` 相互切换时，因为预设名都是 `"fixed"`，`tracker.setTargetMode("fixed")` 命中 `if (last_preset_ == preset) return;`（`src/tracker.hpp:105`），**不会清空已有轨迹**，但 `run_mode` 变化会立即让 `selectOutput()` 在最左和最右已确认轨迹之间切换。

### 3.3 分帧、粘包、半包边界与异常行为（异常点 F5）

1. **半包直接丢弃**：若 `async_read_some` 单次只读到 1 字节（例如先到 `0xAA`，下一毫秒才到 `target`），`data.size() < 2` 直接 `return`，且**没有缓存该字节**，导致下一字节到来时因不再以 `0xAA` 开头也一起被丢弃。
2. **粘包仅解析首帧**：若单次读到多帧粘包（例如 4 字节 `[0xAA, 0x01, 0xAA, 0x03]`），`from_vector<ReceiveFrame>` 只 `memcpy` 前 2 字节，后面的最新指令被静默丢弃。
3. **错位无法重同步**：若单次读到的缓冲首字节不是 `0xAA`（如前面夹杂 1 字节噪声 `[0x00, 0xAA, 0x02]`），代码不会在 `data` 中向后搜寻 `0xAA`，整块数据直接丢弃。
4. **跨线程无锁写入**：上述回调全程在 `SerialDriver::io_thread_` 执行，未与主线程加锁（详见 [并发专题 4.2](./ConcurrencyAndThreading.md#42-串口回调无锁修改-run_mode-与-tracker高危并发缺陷-f1)）。

---

## 四、实际使用接口 vs 仅定义未使用/遗留接口对照表

为避免阅读源码时被冗余代码误导，下表严格区分“参与实际串口/输出链路”与“仅定义未使用或已废弃”的内容（**【已确认事实】**）：

| 符号 / 结构 / 文件 | 位置 | 实际状态 | 说明 |
|---|---|---|---|
| `SendDartCmdData` + `calc_sum()` | `src/main.cpp:22-32` | **实际发送** | 8 字节打包经 `to_vector()` + `serial.write()` 发出 |
| `ReceiveFrame` + `TargetType` + `valid()` | `src/main.cpp:34-49` | **实际接收** | 2 字节经 `from_vector()` 在 `cb_` 中解析 |
| `SerialDriver`（当前版） | `src/serial_driver.hpp:31-246` | **实际运行** | 负责 `/dev/ttyACM0` 异步收发与自动重连 |
| `selectOutput` → `pickLeftmost` / `pickRightmost` | `src/main.cpp:200-203`、`src/tracker.hpp:159-197` | **实际输出** | 决定发往串口的目标横坐标 |
| `cy_norm` | `src/main.cpp:338, 345, 383` | **仅本地 HUD 显示，不发送** | 未进入 `SendDartCmdData` |
| `GreenLight::radius` | `src/type.hpp:8` | **仅定义，全程未读写** | 检测器未赋值，跟踪器与串口均未读取 |
| `KalmanTracker::bestTrack()` / `setMode()` / `tracks()` | `src/tracker.hpp:100-102, 135-157, 219` | **仅定义，从未调用** | 主程序未调用 |
| `test/asio.cpp` 中的 `SerialPortConfig` / `init_port` / `set_error_callback` | `test/asio.cpp:5-17` | **已废弃旧测试代码** | 与当前 `SerialDriver` 接口完全不兼容，未接入 CMake |

---

## 五、待向电控 / 学长确认的接口问题

仅凭当前上位机源码无法确定以下协议细节，严禁自行假设，须与下位机（电控）源码对照核实：

1. **TX 无帧头同步机制**：`SendDartCmdData` 没有帧头字节，下位机是依赖 USB CDC 单次发送 8 字节的 USB 包边界、UART IDLE 空闲中断，还是定长 DMA + 校验和来定帧的？一旦上位机 `write_queue_` 连续写出两包产生粘包，下位机是否会错位？
2. **字节序与浮点格式**：确认下位机（如 ARM Cortex-M STM32）与上位机一致采用小端序 IEEE 754 `float` + 小端序 `uint32_t`。
3. **全零帧（`0.0f, sum=0`）的控制语义**：下位机收到 `diff_center_norm == 0.0f` 时，如何处理“无目标”与“刚好居中”的不可区分性？是否仅令 PID 误差为 0（保持当前 Yaw 角不动）？
4. **正负号方向与 `serial_offset = 0.1`**：`diff_center_norm > 0`（目标在画面右侧）在下位机控制律中对应向左还是向右转？`+0.1` 偏置对应多少像素或多少角度，是机械偏心标定还是临时赛场修正值？
5. **RX 发送频率与时机**：下位机发 `0xAA + TargetType` 是在裁判系统/遥控器切换状态时单次发送，还是周期发送（例如 10 Hz / 50 Hz）？如果是高频发送，无锁修改 `run_mode` 的竞态暴露窗口将大幅增大。
6. **5 种 `TargetType` 的赛场语义**：`TARGET_BASE_RAND`、`TARGET_BASE_RAND_MOVE`、`TARGET_BASE_END_MOVE` 具体对应 RoboMaster 飞镖机制中哪些阶段的引导灯运动规律？
