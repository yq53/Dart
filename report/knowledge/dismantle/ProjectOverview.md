# 旧项目工程概览（`dart_vision_jia`）

> 返回：[旧项目拆解导航](./README.md) ｜ [共享知识库索引](../README.md) ｜ [report 入口](../../README.md) ｜ 相关文档：[目录与文件导航](./DirectoryMap.md)
>
> **路径约定**：文中未加前缀的源码路径均相对于工作区下的 `dart_vision_jia/` 目录；行号按文本逻辑行标注。

---

## 一、项目定位

**【已确认事实】**

- `dart_vision_jia/` 是一个面向 Linux 平台的 **C++14 单进程多线程工业视觉上位机应用**（CMake 工程名 `dart_vision`，可执行文件 `bin/vision`，见 `CMakeLists.txt:2,9,47`、`src/main.cpp:163`）。
- 从源码模块构成来看，当前主程序负责连接海康（Hikrobot）USB3 工业相机采集图像，经过单帧视觉候选提取与多目标状态管理后，通过串口与下位机进行双向通信，同时提供可选的 OpenCV 本地调试界面、异步视频录制与单次运行摘要日志功能（`src/main.cpp:1-9,180-275,283-410`）。
- 仓库根目录另含一个独立的 Python Flask 视频流脚本 `web.py` 及其 32 位 ARM 打包产物 `dist/web/`，用于从共享内存 `/dev/shm/debug_frame` 读取 JPEG 并提供 HTTP MJPEG 流（`web.py:1-76`）。但当前 C++ 源码中**不存在**写入 `/dev/shm/debug_frame` 的代码，两者已处于解耦状态。
- 现存 Git 历史共 18 次提交，提交日期跨度为 `2026-05-10` 至 `2026-05-18`（首个提交 `b94c30a` 已包含海康 SDK、YAML 加载、Boost.Asio 与 systemd 相关文件，最新提交为 `8c41e7c`）。仅凭该提交区间无法直接确认早期开发总耗时。

**【合理推断】**

- 仓库中并存大量未启用或过时的外围文件（`README.md` 中的 `config.toml` 与 `/home/pico`、`test/` 中的 `<uvc.hpp>`/`toml++` 与 `/home/hy/RV1106/...`、`.gitmodules` 中的 `asio`/`tomlplusplus`、`toolchain/toolchain-rv1106.cmake`、`dist/web/` ARM32 产物）。据此可推断项目或其前置代码可能曾面向早期 UVC / TOML / ARM32 原型，但因这些痕迹在首个提交 `b94c30a` 即已存在，具体演进顺序与历史来源仍需向原开发者确认。

---

## 二、技术栈与依赖

### 2.1 语言与标准

- **主程序**：C++（`CMakeLists.txt:2,4-5` 声明 `LANGUAGES CXX` 与 `CMAKE_CXX_STANDARD 14`；注：`src/detect.hpp:260-265` 使用了 C++20 才标准化的 designated initializers 语法 `.score = area`，依赖 GNU/Clang 编译器扩展）。
- **辅助调试脚本**：Python 3（`web.py`，仓库无 `requirements.txt`，但 `dist/web/_internal/` 内含 `libpython3.10.so.1.0` 与 `flask-3.1.2.dist-info`）。
- **构建与运维脚本**：CMake（最低声明 3.5）、Bash Shell、YAML 配置、Linux `systemd` 服务单元。

### 2.2 第三方依赖分级清点

下表严格区分“当前构建实际使用”“进入现存链接命令但源码未直接调用”与“未启用/历史遗留”三类依赖：

| 依赖项 | 来源形态 | 当前状态 | 源码与构建依据 | 用途说明 |
|---|---|---|---|---|
| **OpenCV** | 系统/本地安装库 | **实际调用** | `CMakeLists.txt:15,37`；`src/hik.hpp:8-9`、`src/detect.hpp:3-5`、`src/main.cpp:17`、`utils/recorder.hpp:8-10` | 图像矩阵、色彩空间转换、轮廓处理、GUI 窗口显示、`cv::VideoWriter` 录像 |
| **HikSDK (MVS)** | 本地 SDK（依赖 `MVCAM_SDK_PATH`） | **实际调用** | `CMakeLists.txt:17,41`；`cmake/FindHikSDK.cmake`；`src/hik.hpp:2,180-240` | 海康工业相机 USB 设备枚举、参数设置与图像缓冲获取 |
| **Boost.Asio / Boost.System** | 系统库（CMake 声明最低 1.58） | **实际调用** | `CMakeLists.txt:12,38`；`src/serial_driver.hpp:3,59,130-131,178,208` | 串口异步读写与断线重连（使用 Boost 1.58 兼容的 `io_service` 接口） |
| **yaml-cpp** | 系统/本地安装库 | **实际调用** | `CMakeLists.txt:18,42`；`src/main.cpp:167` 及各模块构造函数 | 解析运行时配置文件 `config.yaml` |
| **Eigen3** | 系统库 | **实际调用** | `CMakeLists.txt:16,40`；`src/tracker.hpp:6,476-483`；`3rdparty/KalmanHyLib/extended_kalman_filter.hpp:3` | 状态/观测矩阵与向量运算 |
| **Ceres** | 系统库 | **源码间接使用（模板）** | `CMakeLists.txt:19,43`；`3rdparty/KalmanHyLib/extended_kalman_filter.hpp:4,93`；`build/CMakeFiles/vision.dir/link.txt:1` | 未被 `src/` 直接 `#include`，由内嵌库通过 `<ceres/jet.h>` 使用 `ceres::Jet` 模板；虽进入现存链接命令，但现存 `bin/vision` 的 ELF `NEEDED` 未含其动态库 |
| **pthread** | 系统线程库 | **实际需要** | `CMakeLists.txt:39`；`src/main.cpp:19,273-275`、`src/serial_driver.hpp:76`、`utils/recorder.hpp:40` | 支撑 C++ 标准库 `std::thread` |
| **Hungarian** | 仓库内嵌源码（vendored） | **实际编译调用** | `CMakeLists.txt:25,31`；`3rdparty/Hungarian/Hungarian.{h,cpp}`；`src/tracker.hpp:2,305-307` | 二分图匹配求解（BSD 注释，无独立 LICENSE 文件） |
| **KalmanHyLib** | 仓库内嵌头文件（vendored） | **部分调用** | `CMakeLists.txt:26`；`src/tracker.hpp:3,40` | 仅包含 `extended_kalman_filter.hpp`；库内其余 4 个 `.hpp` 未被引用 |
| **Boost.Thread** | 系统库（CMake 声明最低 1.58） | **进入现存链接命令，主程序源码未直接使用** | `CMakeLists.txt:12,38`；`build/CMakeFiles/vision.dir/link.txt:1` | `src/` 与 `utils/` 中无 `boost::thread` 调用（线程使用 `std::thread`）；现存 `bin/vision` 的 ELF `NEEDED` 中未出现该动态库 |
| **Flask (Python)** | 独立脚本 / PyInstaller 打包 | **独立未接入主流程** | `web.py:1,67-76`；`dist/web/` | 仅用于独立 MJPEG 调试服务，不被 CMake 构建也不被 `setup_service.sh` 启动 |
| **MvSDK / ONNX Runtime / TensorRT** | 自定义 Find 模块 | **未启用/遗留** | `cmake/FindMvSDK.cmake`、`FindOrt.cmake`、`FindTensorRT.cmake` | `CMakeLists.txt` 未调用对应 `find_package()` |
| **asio / tomlplusplus** | `.gitmodules` 声明 | **遗留空声明** | `.gitmodules:1-6`；`test/asio.cpp`、`test/toml.cpp` | `3rdparty/` 下不存在这两个目录，`git submodule status` 为空 |

---

## 三、构建系统概述

### 3.1 构建入口与目标结构

**【已确认事实】**

- **唯一构建入口**：`CMakeLists.txt`（共 48 行）。辅助构建脚本为 `run.sh`（支持 `build` / `clean` / `rebuild`，默认 `build`，并导出 `/opt/MVS` 相关环境变量，`run.sh:4-36`）。
- **构建产物目标**：
  - 库目标 `dart_vision`（未显式指定 `STATIC/SHARED`，库类型取决于 `BUILD_SHARED_LIBS`，现存构建产物为静态归档 `build/libdart_vision.a`）：源码列表 `SOURCES` 包含 `src/main.cpp` 与 `3rdparty/Hungarian/Hungarian.cpp`（`CMakeLists.txt:29-35`、`build/CMakeFiles/dart_vision.dir/link.txt:1`）。
  - 可执行文件 `vision`：源码为 `src/main.cpp`，链接 `dart_vision`，输出路径通过 `CMAKE_RUNTIME_OUTPUT_DIRECTORY` 定向到源码树 `bin/` 目录（`CMakeLists.txt:9,47-48`）。
- **头文件包含路径**：通过全局 `include_directories()` 添加项目根目录、`src/`、`utils/`、`3rdparty/Hungarian/` 与 `3rdparty/KalmanHyLib/`（`CMakeLists.txt:21-27`）。
- **未接入构建的目录**：`test/`（3 个 `.cpp`）、`web.py`、`toolchain/toolchain-rv1106.cmake` 均未被 `CMakeLists.txt` 或 `run.sh` 引用；工程中不存在 `install()`、`enable_testing()` 或编译告警选项（如 `-Wall`）。

### 3.2 已确认的构建工程问题

1. **`src/main.cpp` 被重复编译**：`src/main.cpp` 同时出现在 `add_library(dart_vision ...)` 与 `add_executable(vision ...)` 中（`CMakeLists.txt:30,47`），根目录 `compile_commands.json` 也证实生成了 `dart_vision.dir/src/main.cpp.o` 与 `vision.dir/src/main.cpp.o` 两份编译记录，且 `build/libdart_vision.a` 中包含 `T main` 符号。虽然链接静态库时因 `vision` 自身对象文件已提供 `main` 未触发重复定义错误，但这导致该翻译单元多编译一次，且库目标夹带程序入口 `T main`（若后续拆分或转为共享库易引入符号冲突）。
2. **`CMAKE_BUILD_TYPE` 被硬编码覆盖**：`CMakeLists.txt:7` 直接执行 `set(CMAKE_BUILD_TYPE Release)`，会覆盖命令行传入的 `-DCMAKE_BUILD_TYPE=Debug`。
3. **`FindHikSDK.cmake` 依赖环境变量且存在变量覆盖瑕疵**：未设置 `MVCAM_SDK_PATH` 时直接返回未找到（`cmake/FindHikSDK.cmake:21-28`）；此外第 119 行设置 `HikSDK_LIBS` 为 `HikSDK::HikSDK`，但在第 144 行又被覆盖为不存在的目标名 `hiksdk`（当前 `CMakeLists.txt:41` 直接链接 `HikSDK::HikSDK`，故暂未触发报错）。
4. **现有 `build/` 目录处于多环境混杂状态**：`build/CMakeCache.txt` 记录了 `Ninja` 生成器、`clang++`、`Debug` 与另一本地路径（`/home/yq/my_project/cpp/飞镖/dart_vision_jia`），但目录中无 `build.ninja`，却同时存在来自 `/home/robo/dart_vision_jia` 与 GCC 的 `build/Makefile` 和对象文件。**该 `build/` 目录不可直接增量复用**。
5. **交叉工具链默认缺少 sysroot**：`toolchain/toolchain-rv1106.cmake:6` 将 `CMAKE_SYSROOT` 注释掉，但第 13–23 行仍引用 `${CMAKE_SYSROOT}`；若外部未显式传入 `CMAKE_SYSROOT`，会展开为空的 `--sysroot=` 参数。
6. **二进制产物与运行库依赖**：仓库内已跟踪的 `bin/vision` 为 **x86-64 ELF**（GCC 11.4.0 编译，RUNPATH 为 `/usr/local/lib:/opt/MVS/lib/64`，依赖 OpenCV 4.10 动态库），而 `dist/web/web` 为 **ARM 32-bit (armhf)**、`env.sh` 指定 `/opt/MVS/lib/aarch64`，呈现明显的多平台并存痕迹。

---

## 四、通用软件架构概述

### 4.1 代码组织风格

**【已确认事实】**

- **Header-Only 业务模块 + 单 `main.cpp` 组合根（Composition Root）**：`src/` 下除 `main.cpp` 外的 7 个文件及 `utils/` 下的 2 个文件均为 `.hpp` 头文件，全部由 `src/main.cpp:1-9` 直接包含并在单一编译单元内编译。
- **按配置节直传 `YAML::Node`**：主程序启动时加载根目录 `config.yaml`，将各顶级节直接传入对应模块构造函数（`Detect(config["detect"])`、`HikCamera(config["hik"])`、`SerialDriver(config["serial"])`、`KalmanTracker(config["tracker"])`、`Recorder(config["recorder"])`，见 `src/main.cpp:167,182-194`）。
- **单进程多线程流水线**：主程序通过两级有界线程安全队列串联采集与处理线程，串口 I/O 与视频写盘各自运行在独立工作线程中。

### 4.2 模块与线程数据流拓扑

下图基于 `src/main.cpp`、`src/hik.hpp`、`src/detect.hpp`、`src/tracker.hpp`、`src/serial_driver.hpp`、`utils/recorder.hpp`、`utils/logger.hpp` 及 `web.py` 实际源码绘制：

```mermaid
flowchart LR
    subgraph External_In["外部输入与配置"]
        CFG["config.yaml"]
        CAM_HW["Hikvision USB3 相机"]
        MCU_RX["下位机串口输入 (/dev/ttyACM0)"]
    end

    subgraph Vision_Proc["vision 主进程 (C++14 多线程)"]
        direction LR
        subgraph T_Cam["相机线程 (camera_thread_fn)"]
            HIK["HikCamera::read()"]
        end

        Q1["ThreadSafeQueue&lt;FramePacket&gt;<br/>(frame_queue_size=2, 满丢旧帧)"]

        subgraph T_Det["检测线程 (detect_thread_fn)"]
            DET["Detect::detect()"]
        end

        Q2["ThreadSafeQueue&lt;ResultPacket&gt;<br/>(result_queue_size=1, 满丢旧帧)"]

        subgraph T_Main["主线程 (main loop)"]
            LOOP["主循环分发<br/>(有结果 / 10ms 超时分支)"]
            TRK["KalmanTracker::update()<br/>+ selectOutput()"]
            OVL["状态叠加绘制<br/>(enable_gui || recorder.enabled())"]
            GUI["OpenCV GUI 显示<br/>(仅 enable_gui)"]
            LOG["RunLogger<br/>(双分支累计，退出时保存)"]
        end

        subgraph T_Ser["串口 I/O 线程 (SerialDriver::run_io)"]
            SER_RX["async_read_some 回调<br/>(无锁修改 run_mode 与 tracker)"]
            SER_TX["async_write 异步写队列"]
        end

        subgraph T_Rec["可选录像写线程 (仅 recorder.enable=true 时创建)"]
            REC_Q["内部队列 (size=2)"]
            REC_W["cv::VideoWriter"]
        end
    end

    subgraph External_Out["外部输出与存储"]
        MCU_TX["下位机串口输出<br/>(8B 定长帧接口)"]
        DISK_LOG["data/log/*.log"]
        DISK_VID["data/video/*.avi"]
    end

    subgraph Web_Sub["独立子系统 (当前与 C++ 解耦)"]
        SHM["/dev/shm/debug_frame<br/>(当前 C++ 无写入方)"]
        WEB["web.py / dist/web/web<br/>(Flask MJPEG :5000/video)"]
    end

    CFG -. "初始化加载" .-> Vision_Proc
    CAM_HW --> HIK
    HIK --> Q1 --> DET --> Q2 --> LOOP
    LOOP --> TRK
    LOOP --> LOG --> DISK_LOG
    TRK --> SER_TX --> MCU_TX
    MCU_RX --> SER_RX
    SER_RX -. "无锁写共享状态" .-> TRK
    TRK -. "有结果且需叠加" .-> OVL
    OVL -. "enable_gui" .-> GUI
    OVL -. "recorder.enabled()" .-> REC_Q --> REC_W --> DISK_VID
    SHM -. "只读 mmap" .-> WEB
```

### 4.3 运行生命周期与关键机制

1. **程序入口与环境判定**（`src/main.cpp:69-83,163-196`）：
   - `int main()` 不接收命令行参数，固定读取当前工作目录下的 `config.yaml`（`src/main.cpp:163,167`）。
   - 检查环境变量 `DART_VISION_HEADLESS` 与 `DISPLAY`/`WAYLAND_DISPLAY`；若无图形会话或设置了 headless（如 `setup_service.sh:84` 注入的 `DART_VISION_HEADLESS=1`），自动关闭 GUI 开关并在 OpenCV 窗口初始化异常时回退到无头模式。
2. **启动顺序**（`src/main.cpp:249-275`）：依次执行 `camera.init()` → `camera.start()` → `recorder.init()`（仅 `recorder.enable=true` 时创建写盘线程，`utils/recorder.hpp:35-40`）→ `serial.start(callback)` → 启动 `cam_thread` 与 `det_thread`。
3. **主循环节奏**（`src/main.cpp:283-395`）：主线程以 10 ms 超时从 `result_q` 取结果；无论取到结果还是超时，都会累加对应运行日志计数、调用 `tracker.update(...)` 并向串口发送一帧定长输出帧（`SendDartCmdData`）。仅在收到结果帧时检查距上次刷新是否已过至少 2 秒以更新结果 FPS（持续超时时会跳过该检查），并同步给 `Recorder` 用于跳帧录制（`src/main.cpp:315-324`）；随后在 `enable_gui || recorder.enabled()` 时绘制叠加层，并分别按 `enable_gui` 与 `recorder.enabled()` 执行显示和录像入队（`src/main.cpp:358-394`）。
4. **正常进入清理后的退出顺序**（`src/main.cpp:63-67,397-410`）：`SIGINT`/`SIGTERM` 信号处理仅将 `app_running` 置为 `false`；主循环正常退出后依次保存 `RunLogger`、停止 `recorder`、停止两个队列、`join` 采集与检测线程、最后才调用 `serial.stop()` 与 `camera.stop()` 并关闭 GUI 窗口。需要注意，若程序仍阻塞在 `HikCamera::init()` 或重连循环（见下文 4.4），仅改 `app_running` 无法中断 `HikCamera` 内部依赖 `running_` 的重试循环（`src/hik.hpp:178-190`）。
5. **服务托管**（`setup_service.sh:75-96`）：通过 systemd 生成 `dart_vision.service`，设置 `WorkingDirectory` 为项目根、`Environment=DART_VISION_HEADLESS=1`、`EnvironmentFile=-$WORK_DIR/env.sh`、`Restart=always`、`KillSignal=SIGINT`。

### 4.4 通用工程架构风险与待关注点（基于源码事实）

- **跨线程无锁共享状态**：
  - 串口 I/O 线程回调（`src/main.cpp:253-271`）直接修改主线程使用的 `run_mode` 并调用 `tracker.setTargetMode(...)`（内部执行 `tracks_.clear()`，`src/tracker.hpp:104-112`），与主线程无互斥保护。
  - `src/detect.hpp:12-17` 将 HSV 阈值定义为头文件全局变量，GUI 交互（主线程 `handleKey` / trackbar 回调）与检测线程存在跨线程并发读写。
- **头文件 ODR 隐患**：`src/detect.hpp:12-51`（全局变量与非 `inline` 函数）和 `src/tracker_mode.hpp:25-28`（非 `inline` 函数）若未来被多个 `.cpp` 包含会产生重复定义链接错误；`3rdparty/Hungarian/Hungarian.h:19` 包含 `using namespace std;` 污染全局命名空间。
- **启动阻塞路径**：`HikCamera::init()` 内部找不到目标 SN 时在 `while (running_)` 中持续重试（`src/hik.hpp:178-238`），且不检查 `app_running`，无相机连接时可能在进入主循环前阻塞。
- **串口分帧与异常处理边界**：`SerialDriver::start_read()` 使用 `async_read_some` 直接把单次收到的任意字节块回调给上层（`src/serial_driver.hpp:177-199`），上层仅判断长度 ≥ `sizeof(ReceiveFrame)` 并校验首字节 `0xAA`（`src/main.cpp:254-258`），未做粘包/半包缓存；`HikCamera::read()` 取 `CVT_MAP_RGB` 别名 `ref_cvt` 后调用 `ref_cvt.at(pixel_type)` 且调用线程未捕获 `std::out_of_range` 异常（`src/hik.hpp:84-96`、`src/main.cpp:132-142`）。

---

## 五、主要软件模块及其职责

| 模块 | 源码位置 | 核心类/结构 | 工程职责与接口边界 |
|---|---|---|---|
| **主控编排与协议入口** | `src/main.cpp` | `main()`、`SendDartCmdData`、`ReceiveFrame`、`FramePacket`、`ResultPacket` | 组合根；信号处理、配置加载、headless 降级、线程与队列生命周期管理、串口协议结构体编解码、GUI 叠加渲染及主循环调度 |
| **海康相机驱动封装** | `src/hik.hpp` | `HikCamera` | 封装 MVS SDK：按 SN 枚举并打开 USB3 相机、配置帧率/曝光/增益、同步取图并转换像素格式为 BGR、取图失败时自动 `restart()`；内部保留未启用的 `daemon_thread_`/`hik_capture_loop()` 遗留代码 |
| **有界线程安全队列** | `src/thread_safe_queue.hpp` | `ThreadSafeQueue<T>` | 线程间解耦容器；支持有界容量（满时丢弃最旧元素以优先保证最新帧）、带超时的 `pop()` 与 `stop()` 唤醒 |
| **单帧视觉检测模块** | `src/detect.hpp`、`src/type.hpp` | `Detect`、`GreenLight` | 接收 BGR 图像，输出 `std::vector<GreenLight>` 候选结果与可选 mask；支持 ROI 裁剪配置与 OpenCV trackbar 交互调参（内部保留已注释的 ARM NEON 通道差分旧路径） |
| **多目标状态管理模块** | `src/tracker.hpp`、`src/tracker_mode.hpp` | `KalmanTracker`、`Track`、`TrackInfo`、`TrackerMode`、`ModeParams` | 维护目标轨迹生命周期（`TENTATIVE`/`CONFIRMED`/`LOST`）、调用 `KalmanHyLib` 与 `Hungarian` 完成帧间状态更新与关联、响应模式 preset 切换并向主程序提供输出选择接口（`pickLeftmost`/`pickRightmost`/`bestTrackInfo`） |
| **异步串口驱动** | `src/serial_driver.hpp` | `SerialDriver`、`from_vector`、`to_vector` | 基于 Boost.Asio `io_service` 封装串口打开、断线自动重连、异步读回调与异步写队列；提供 POD 结构体与 `std::vector<uint8_t>` 的原始字节转换工具 |
| **异步视频录制工具** | `utils/recorder.hpp` | `Recorder` | 独立写盘线程 + 二级内部队列；按主流水线 FPS 自动跳帧、按比例缩放并将叠加帧以指定 FourCC（默认 `MJPG`）写入 `data/video/YYYYmmdd_HHMMSS.avi` |
| **运行摘要日志工具** | `utils/logger.hpp` | `RunLogger` | 记录单次运行的起止时间、持续时长、关键配置快照及计数器（`control_frames`、`result_timeouts`），退出时写入 `data/log/YYYYmmdd_HHMMSS.log` |
| **独立 Web 视频流服务** | `web.py` | Flask `app`、`mjpeg_stream()` | 独立进程；只读映射 `/dev/shm/debug_frame`（4B 长度 + JPEG），通过 `http://0.0.0.0:5000/video` 提供 MJPEG 流；当前无配套 C++ 写入端 |

---

## 六、已确认信息、合理推断与待确认问题

### 6.1 已确认事实（重点摘要）

1. **`config.yaml` 与源码存在多处配置偏差**：
   - `config.yaml:23` 写成 `·  roi:`（行首含 UTF-8 字符 `U+00B7`，经 `git blame` 追溯在提交 `1ef058a` 引入），导致 YAML 将其解析为顶层键 `·  roi` 而非 `detect.roi`，`src/detect.hpp:169` 读取 `config["roi"]` 永远为空，ROI 配置无法生效。
   - `config.yaml:18` 的 `detect.D_threshold` 已无代码读取；`config.yaml:21` 的 `detect.contours.max_area` 虽读入 `max_area_`（`src/detect.hpp:154`），但在 `detect()` 过滤循环中未被使用（`src/detect.hpp:239-269`）。
   - `config.yaml:63-65` 的 `tracker.auto_maneuver` 未被 `KalmanTracker` 构造函数读取（代码使用成员默认值 `20` 和 `3.0`，`src/tracker.hpp:509-510`）。
   - `config.yaml:34` 定义 `tracker.mode`，主程序将其用于决定 `selectOutput()` 的左/右输出选择（`src/main.cpp:198-203`）并将初始值记入运行摘要日志（`src/main.cpp:205`），但不传给 `KalmanTracker` 构造函数；`KalmanTracker` 构造函数实际查找的是 `config.yaml` 中并不存在的 `initial_mode` 与 `target_mode`（`src/tracker.hpp:80,91`），故启动时恒回退默认值 `"stationary"` / `"fixed"`。
2. **`README.md` 与 `test/` 已与当前主程序脱节**：
   - `README.md:1-4` 给出 `./vision config.toml false` 与 `/home/pico/arm_lib`，而当前 `main()` 无命令行参数、固定加载 `config.yaml`、产物位于 `bin/vision`。
   - `test/` 下 3 个文件均未接入 CMake，且各自存在当前工程缺失的接口或依赖：`test/asio.cpp:5-17` 调用与当前 `src/serial_driver.hpp` 不匹配的旧串口 API，`test/camera.cpp:1` 引用仓库未提供的 `<uvc.hpp>`，`test/toml.cpp:2` 依赖当前构建未提供的 `<toml++/toml.h>`。
3. **仓库包含已提交的二进制产物与工作区未提交变动**：
   - `bin/vision`（x86-64，480 KB）和 `dist/web/`（ARM32，63 个文件，13 MB）均在 Git 跟踪范围内；`data/log/` 与 `data/video/` 当前为空目录。
   - 旧仓库工作区存在两处未提交改动（暂存区无差异）：`.gitignore` 末尾新增了 `*.agents` 与 `compile_commands.json`；根目录 `compile_commands.json` 在 HEAD 中为指向 `build/compile_commands.json` 的符号链接，在工作区被替换为普通文件（`git status` 显示 `T`）。

### 6.2 合理推断

- **多平台与历史遗留线索推断**：结合 `toolchain/toolchain-rv1106.cmake`、`README.md`（`/home/pico`）、`test/`（`/home/hy/RV1106/...`、`uvc.hpp`、`toml++`）、`.gitmodules`（`asio`、`tomlplusplus`）与 `dist/web/`（ARM32），可合理推断仓库残留了早期 ARM32/RV1106、UVC 与 TOML 原型线索；同时 `run.sh`/`bin/vision`（x86-64）、`env.sh`（`/opt/MVS/lib/aarch64`）与 `scp.sh`（同步至 `dji@192.168.10.22:/home/dji/dart_vision`）表明存在多环境构建或部署痕迹，但具体迁移顺序与目标主机架构仅靠现有文件无法最终确认。
- **`build/` 混杂成因推断**：`build/` 极大概率是在跨机器打包或拷贝后又被局部重新配置所致，导致 `CMakeCache.txt`（Ninja + clang++ + 旧路径）与 `Makefile`/`.o`（Unix Makefiles + GCC + `/home/robo`）共存。
- **串口回调并发风险定位**：串口 I/O 线程回调直接修改 `run_mode` 并调用 `tracker.setTargetMode(...)`（`src/main.cpp:253-271`），从 C++ 内存模型看属于无锁跨线程共享写，构成明确的线程所有权与数据竞争隐患（其实际触发概率无法仅凭源码判断）。

### 6.3 待确认问题（需后续结合硬件/电控/原开发者核实）

| 类别 | 待确认问题 | 现有线索 |
|---|---|---|
| **目标部署平台** | 实际比赛机载计算平台是 x86-64、ARM64（`env.sh:6` 指向 `aarch64`）还是 ARM32（`dist/web` 与 `toolchain-rv1106` 指向）？`scp.sh` 目标主机 `dji@192.168.10.22` 的实际架构与型号是什么？ | `bin/vision`（x86-64）、`env.sh`（aarch64）、`dist/web/web`（ARM32）、`scp.sh`（仅记录同步主机与路径）四者不一致 |
| **硬件与 SDK 环境** | 实际使用的海康相机型号、镜头、输出分辨率/像素格式及目标机 MVS SDK、OpenCV 版本是什么？`config.yaml:2` 中的 `target_sn: DA1094115` 是否仍对应当前设备？ | `src/hik.hpp:76-83` 仅映射 6 种像素格式；`bin/vision` 链接 OpenCV 4.10 |
| **上下位机串口接口协议** | 上下位机之间双向定长帧（接收 2B 帧头 `0xAA` 结构与发送 8B 带校验结构）的字节序、分帧/粘包约定、校验规则与空帧/心跳策略如何定义？ | `src/main.cpp:22-49,253-271,299-307`、`src/serial_driver.hpp:177-199`；当前接收侧无拆包/粘包缓冲 |
| **Web 调试子系统** | `/dev/shm/debug_frame` 的写入端是否存在于外部独立程序或更早版本？`web.py` / `dist/web/` 在新赛季是否仍需保留？ | 全仓仅 `web.py` 读取该共享内存，无 C++ 写入代码 |
| **配置与运行基线** | `config.yaml` 是否为上赛季赛场最终配置？第 23 行 `·  roi:` 是误输入还是有意临时禁用？`data/log` 与 `data/video` 为空是打包前清理还是未留存？ | `git blame` 指向 `1ef058a`；`data/` 下 0 文件 |
| **本地未提交变更与构建兼容性** | `dart_vision_jia/` 工作区中 `.gitignore` 与 `compile_commands.json` 的未提交改动是何时/为何产生的？目标编译器对 C++14 下 designated initializers（`src/detect.hpp:260-265`）及 CMake 版本策略的兼容性如何？ | `git status` 显示 `M .gitignore`、`T compile_commands.json`；本阶段未执行编译 |

---

## 七、推荐的后续源码阅读顺序

建议下一阶段（Phase 1.2）按“先主干、再外设与协议边界、后辅助与遗留”的顺序分四步精读：

1. **第一顺位 — 运行骨架与并发边界**：
   - `src/main.cpp` → `src/thread_safe_queue.hpp` → `src/serial_driver.hpp`
   - **关注重点**：线程生命周期与退出顺序、队列丢帧策略、串口异步重连状态机、`ReceiveFrame`/`SendDartCmdData` 收发边界，以及回调线程与主线程共享状态的并发问题。
2. **第二顺位 — 硬件采集与配置入口**：
   - `src/hik.hpp` → `config.yaml` → `setup_service.sh` / `env.sh` / `run.sh`
   - **关注重点**：相机枚举阻塞与断线重连逻辑、像素格式转换异常路径、`config.yaml` 各字段实际生效情况与 systemd 无头运行约定。
3. **第三顺位 — 视觉与状态管理模块接口（先接口后内部）**：
   - `src/type.hpp` → `src/detect.hpp` → `src/tracker_mode.hpp` → `src/tracker.hpp`
   - **关注重点**：先厘清数据结构（`GreenLight`、`Track`、`TrackInfo`）、模块公开接口、GUI/ROI 开关、模式 preset 映射与对 `KalmanHyLib`/`Hungarian` 的调用边界（具体算法评估留待需求明确后的专门阶段）。
4. **第四顺位 — 运维工具、辅助服务与构建清理清单**：
   - `utils/recorder.hpp` → `utils/logger.hpp` → `CMakeLists.txt` → `cmake/FindHikSDK.cmake` → `web.py` → `test/`
   - **关注重点**：录像/日志的目录创建与退出落盘行为、CMake 重复编译与依赖清理点、`web.py` 与 `test/` 的去留决策。
