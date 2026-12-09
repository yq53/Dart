# 旧项目目录与文件导航（`dart_vision_jia`）

> 返回：[旧项目拆解导航](./README.md) ｜ [共享知识库索引](../README.md) ｜ [report 入口](../../README.md) ｜ 相关文档：[工程概览](./ProjectOverview.md)
>
> **统计说明**：源码文件行数按文本逻辑行统计（部分文件末尾无换行符，与 `wc -l` 输出可能相差 1）；目录大小统一按 `du -sh` 磁盘占用口径统计；缓存、构建产物与大型内部目录仅做裁剪展示并说明归属与规模。

---

## 一、裁剪后的项目目录树

```text
dart_vision_jia/
├── CMakeLists.txt                   # [构建入口] 唯一 CMake 构建定义 (C++14, 目标 dart_vision + vision)
├── config.yaml                      # [运行配置] 主程序唯一配置文件 (第 23 行 roi 键名存在字符损坏)
├── README.md                        # [文档/遗留] 仅 4 行，内容已严重过时 (仍写 config.toml 与旧路径)
├── web.py                           # [独立脚本] Flask MJPEG 视频流服务 (读 /dev/shm/debug_frame，当前无 C++ 写入端)
├── run.sh                           # [构建脚本] 本地 build / clean / rebuild 封装 (x86 MVS 环境变量)
├── env.sh                           # [部署配置] systemd EnvironmentFile (指向 /opt/MVS/lib/aarch64)
├── scp.sh                           # [部署脚本] rsync 同步至 dji@192.168.10.22 (硬编码 /home/robo 路径)
├── setup_service.sh                 # [部署脚本] systemd 服务 (dart_vision.service) 安装/启停/日志管理
├── format.sh                        # [开发脚本] 对 src/ 与 test/ 执行 clang-format (不含 utils/)
├── .clang-format                    # [工具配置] 代码格式化规范 (声明 Standard: Cpp11)
├── .gitignore                       # [Git 配置] 忽略规则 (工作区有未提交修改；未忽略 bin/、dist/、data/)
├── .gitmodules                      # [Git/遗留] 声明 asio 与 tomlplusplus 子模块 (对应目录均不存在)
├── compile_commands.json            # [生成产物] 编译数据库 (HEAD 为符号链接，工作区变为普通文件，状态 T)
├── src/                             # [项目源码] 核心业务代码 (1 个 .cpp + 7 个 header-only .hpp)
│   ├── main.cpp                     #   主入口、线程/队列编排、串口协议帧、主循环、GUI/录像/日志串联
│   ├── hik.hpp                      #   海康 MVS USB3 相机驱动封装
│   ├── serial_driver.hpp            #   Boost.Asio 异步串口收发与断线重连封装
│   ├── thread_safe_queue.hpp        #   有界线程安全队列 (满时丢弃最旧元素)
│   ├── detect.hpp                   #   单帧候选提取、ROI、HSV 调参 GUI (含已注释的 NEON 旧路径)
│   ├── tracker.hpp                  #   多目标生命周期管理、状态更新与输出选择
│   ├── tracker_mode.hpp             #   TrackerMode 枚举与 ModeParams 参数结构
│   └── type.hpp                     #   共享数据结构 GreenLight
├── utils/                           # [项目源码] 辅助工具模块 (2 个 header-only .hpp)
│   ├── logger.hpp                   #   单次运行摘要日志器 (输出至 data/log/)
│   └── recorder.hpp                 #   异步跳帧缩放录像器 (输出至 data/video/)
├── 3rdparty/                        # [第三方依赖] 源码内嵌 (vendored，非 git submodule)
│   ├── Hungarian/                   #   匈牙利算法 (Hungarian.h / Hungarian.cpp，参与编译)
│   └── KalmanHyLib/                 #   header-only 滤波库 (7 个文件；仅 extended_kalman_filter.hpp 被引用)
├── cmake/                           # [构建模块] 自定义 Find 模块
│   ├── FindHikSDK.cmake             #   唯一启用：查找海康 MVS SDK，定义 HikSDK::HikSDK
│   ├── FindMvSDK.cmake              #   未启用/遗留：MindVision 风格 SDK 查找脚本
│   ├── FindOrt.cmake                #   未启用/遗留：ONNX Runtime 查找脚本
│   └── FindTensorRT.cmake           #   未启用/遗留：TensorRT 查找脚本
├── toolchain/                       # [工具链/遗留] 交叉编译配置 (未接入构建)
│   └── toolchain-rv1106.cmake       #   RV1106 32 位 ARM (arm-linux-gnueabihf) 工具链 (CMAKE_SYSROOT 已注释)
├── test/                            # [测试/遗留] 未接入 CMake，各自存在接口或依赖缺失
│   ├── asio.cpp                     #   旧版 SerialDriver API 串口试验 (与当前 serial_driver.hpp 接口不匹配)
│   ├── camera.cpp                   #   旧版 UVC + TOML 相机试验 (引用仓库未提供的 <uvc.hpp>)
│   └── toml.cpp                     #   旧版 toml++ 配置解析试验 (依赖构建未提供的 toml++，硬编码 /home/hy/RV1106/...)
├── bin/                             # [构建产物] Git 已跟踪
│   └── vision                       #   预编译 x86-64 可执行文件 (依赖 OpenCV 4.10 与 MVS SDK)
├── build/                           # [构建产物/缓存] Git 已忽略 (多机混杂状态，内部文件已裁剪，规模见下表)
├── dist/                            # [构建产物] Git 已跟踪 (内部文件已裁剪，规模见下表)
│   └── web/                         #   PyInstaller onedir ARM32 打包产物 (web 可执行文件 + _internal/ 下递归共 62 个文件)
├── data/                            # [运行时数据] 当前为空目录
│   ├── log/                         #   RunLogger 默认输出目录 (0 文件)
│   └── video/                       #   Recorder 默认输出目录 (0 文件)
├── .cache/                          # [IDE 缓存] Git 已忽略 (clangd 索引缓存，内部文件已裁剪，规模见下表)
├── .vscode/                         # [IDE/遗留] Git 已忽略，ROS2 humble / C++17 遗留配置 (2 个 JSON)
├── .agents/                         # [空目录] 无任何文件 (已被 .gitignore:30 忽略)
└── .git/                            # [版本库元数据] 18 次提交，分支 main，远端 github_01 (已裁剪)
```

---

## 二、主要目录职责说明

| 目录 | 归属类别 | 规模概要 | 职责与现状说明 |
|---|---|---|---|
| `src/` | 项目自身源码 | 8 个文件，1,851 行 | 核心业务与运行主干；除 `main.cpp` 外均为 `.hpp`，由 `main.cpp` 统一包含编译 |
| `utils/` | 项目自身源码 | 2 个文件，190 行 | 通用运维与调试工具（运行摘要日志与异步录像），均为 header-only |
| `3rdparty/` | 第三方依赖（vendored） | 2 个子目录，9 个文件，约 84 KiB | 内嵌的开源/外部 C++ 库，直接提交在仓库树中而非 submodule；当前仅启用 `Hungarian` 全部文件与 `KalmanHyLib/extended_kalman_filter.hpp` |
| `cmake/` | 构建配置 | 4 个 `.cmake` | 通过 `CMAKE_MODULE_PATH` 暴露给 CMake；仅 `FindHikSDK.cmake` 被实际调用，其余 3 个属于未启用/遗留模块 |
| `toolchain/` | 交叉编译配置 | 1 个 `.cmake` | 历史 RV1106（ARM32 `armhf`）交叉工具链文件，未接入 `run.sh`；`CMAKE_SYSROOT` 已注释，外部未提供时会展开为空参数 |
| `test/` | 历史测试代码 | 3 个 `.cpp`，47 行 | 早期独立实验脚本，未接入 CMake/CTest，分别存在旧串口接口不匹配、缺少 `<uvc.hpp>` 与缺少 `toml++` 依赖的问题 |
| `bin/` | 构建产物 | 1 个文件，480 KB | `CMakeLists.txt:9` 指定的输出目录；现存 `bin/vision` 为 x86-64 ELF，已被 Git 跟踪 |
| `build/` | 构建产物与缓存 | 43 个文件，3.5 MB | CMake 中间构建目录；现混杂 Ninja/clang++ 缓存与 Unix Makefiles/GCC 产物，且指向多台机器旧路径，不可直接复用 |
| `dist/` | 构建产物 | 63 个文件，13 MB | `dist/web/` 为 ARM32 (armhf) PyInstaller onedir 打包产物（含 `web` 与 `_internal/` 下递归共 62 个文件，内含 Python 3.10 与 Flask 3.1.2 运行时），已被 Git 跟踪，与当前 C++ 程序解耦 |
| `data/` | 运行时数据目录 | 2 个空子目录，0 文件，12 KiB | `data/log/` 供 `RunLogger` 落盘，`data/video/` 供 `Recorder` 写 AVI；当前均无留存数据 |
| `.cache/` | IDE 索引缓存 | 1,458 个 `.idx`，9.1 MB | `clangd` 后台生成的语言服务索引缓存（`.cache/clangd/index/`），已被 `.gitignore` 忽略 |
| `.vscode/` | IDE 配置（遗留） | 2 个 JSON 文件 | 内含 ROS2 humble（`/opt/ros/humble`）与 C++17 配置，与当前无 ROS2 的 C++14 项目无关 |
| `.agents/` | 空目录 | 0 文件 | 空目录，无隐藏文件；已命中 `.gitignore:30` 的 `*.agents` 规则 |
| `.git/` | 版本控制元数据 | ~12 MB objects | 包含全部 18 次提交历史（因多次提交跟踪 `bin/vision` 及 `dist/` 导致体积偏大） |

---

## 三、主要文件简要说明

### 3.1 项目核心源码（`src/` 与 `utils/`）

| 文件 | 逻辑行数 | 是否参与构建 | 核心符号与职责说明 |
|---|---|---|---|
| `src/main.cpp` | 411 | 是（编入库和可执行文件各 1 次） | 程序唯一入口；定义串口帧 `SendDartCmdData`/`ReceiveFrame` 与队列包 `FramePacket`/`ResultPacket`，负责初始化、headless 判断、线程编排、主循环、GUI 叠加、日志与退出 |
| `src/tracker.hpp` | 516 | 是（由 `main.cpp` 包含） | 定义 `KalmanTracker`、`Track`、`TrackInfo`、`Predict`、`Measure`；负责多目标生命周期管理、模式 preset 切换、关联求解调用及输出轨迹选择 |
| `src/detect.hpp` | 328 | 是（由 `main.cpp` 包含） | 定义 `Detect` 及 HSV 调参全局变量/回调；负责图像预处理、ROI 应用、轮廓候选输出及 mask 调试；内含已注释的 ARM NEON 通道差分旧实现 |
| `src/hik.hpp` | 249 | 是（由 `main.cpp` 包含） | 定义 `HikCamera`；封装海康 MVS SDK 设备按 SN 枚举打开、参数配置、同步取图、像素格式转换及异常 `restart()`；含未启用的内部采集线程旧代码 |
| `src/serial_driver.hpp` | 248 | 是（由 `main.cpp` 包含） | 定义 `SerialDriver` 与字节序列转换模板 `from_vector`/`to_vector`；基于 Boost.Asio 实现串口自动重连、异步读回调与异步写队列 |
| `src/thread_safe_queue.hpp` | 56 | 是（由 `main.cpp` 与 `recorder.hpp` 包含） | 定义泛型有界队列 `ThreadSafeQueue<T>`，满时弹出最旧元素，支持超时 `pop()` 与 `stop()` 唤醒 |
| `src/tracker_mode.hpp` | 30 | 是（由 `main.cpp` 与 `tracker.hpp` 包含） | 定义 `TrackerMode` 枚举、`ModeParams` YAML 参数读取及非 `inline` 映射函数 `modeFromString()` |
| `src/type.hpp` | 13 | 是（由多个源码包含） | 定义检测与状态管理模块共享结构体 `GreenLight`（`score`、`bbox`、`center`、`radius`，其中 `radius` 未默认初始化） |
| `utils/recorder.hpp` | 114 | 是（由 `main.cpp` 包含） | 定义 `Recorder`；维护独立写盘线程与 2 帧内部队列，支持按流水线 FPS 自动跳帧、分辨率缩放与 `MJPG` AVI 录制 |
| `utils/logger.hpp` | 76 | 是（由 `main.cpp` 包含） | 定义 `RunLogger`；记录单次运行的起止时间、持续时长、关键参数与计数，退出时写入 `data/log/*.log` |

### 3.2 构建、配置、部署与辅助文件

| 文件 | 大小 / 行数 | 状态 | 职责与关键事实 |
|---|---|---|---|
| `CMakeLists.txt` | 1.2 KB / 48 行 | 活跃 | 唯一构建入口；声明 C++14、强制 `Release`、查找 6 组依赖、定义库目标 `dart_vision`（库类型取决于 `BUILD_SHARED_LIBS`，现存产物为 `build/libdart_vision.a`）与 `bin/vision` |
| `cmake/FindHikSDK.cmake` | 147 行 | 活跃（唯一启用） | 依据 `MVCAM_SDK_PATH` 搜索 MVS 头文件与库，导出 `HikSDK::HikSDK`；第 144 行有 `HikSDK_LIBS` 变量名覆盖瑕疵 |
| `cmake/FindMvSDK.cmake` / `FindOrt.cmake` / `FindTensorRT.cmake` | 3 个文件 | 未启用/遗留 | 分别对应 MindVision SDK、ONNX Runtime、TensorRT；当前 `CMakeLists.txt` 未调用 |
| `toolchain/toolchain-rv1106.cmake` | 26 行 | 未启用/遗留 | ARM32 `arm-linux-gnueabihf` 交叉工具链；第 6 行 `CMAKE_SYSROOT` 已注释，若外部未传入该变量会展开为空的 `--sysroot=` 参数 |
| `config.yaml` | 2.6 KB / 74 行 | 活跃（有缺陷） | 唯一运行时配置，含 `hik`/`serial`/`detect`/`pipeline`/`tracker`/`recorder` 节；第 23 行 `·  roi:` 键名损坏，另存在 `D_threshold`、`auto_maneuver` 等未生效字段 |
| `run.sh` | 908 B / 37 行 | 活跃 | 本地构建脚本（`build`/`clean`/`rebuild`），导出 x86 MVS 路径并调用 `cmake` + `make`；`clean` 不清理 `bin/vision` |
| `env.sh` | 201 B / 6 行 | 活跃（ARM 路径） | 供 `systemd` `EnvironmentFile` 加载的 MVS 环境变量，无 `export` 前缀，库路径指向 `/opt/MVS/lib/aarch64` |
| `setup_service.sh` | 4.0 KB / 147 行 | 活跃 | 管理 `/etc/systemd/system/dart_vision.service`（支持 `install`/`uninstall`/启停/日志查看），自动注入 `DART_VISION_HEADLESS=1` 并创建 `data/` 子目录 |
| `scp.sh` | 127 B / 5 行 | 特定主机遗留 | 使用 `rsync` 排除 `build`/`bin` 同步代码至 `dji@192.168.10.22:/home/dji/dart_vision`，但硬编码源路径 `/home/robo/dart_vision_jia` 且未排除 `.git`/`.cache`/`dist` |
| `format.sh` / `.clang-format` | 10 行 / 72 行 | 活跃 | 代码格式化脚本与配置；`format.sh` 仅处理 `src/` 与 `test/`（遗漏 `utils/`），`.clang-format` 声明 `Standard: Cpp11` |
| `web.py` | 2.0 KB / 76 行 | 独立/解耦 | Flask HTTP MJPEG 视频流服务（端口 5000，路由 `/video`），读取 `/dev/shm/debug_frame`，当前 C++ 无写入方 |
| `README.md` | 124 B / 4 行 | 已过时 | 仍写旧版 `config.toml`、双命令行参数与 `/home/pico/arm_lib`，末尾有多余字符 `1`，不能代表当前程序真实行为 |
| `test/asio.cpp` / `camera.cpp` / `toml.cpp` | 21 / 10 / 16 行 | 遗留/未接入构建 | 早期试验代码，均未接入 CMake：`asio.cpp` 依赖旧版 `SerialDriver` 接口，`camera.cpp` 引用仓库未提供的 `<uvc.hpp>`，`toml.cpp` 依赖构建未提供的 `toml++` |

### 3.3 第三方依赖文件（`3rdparty/`）

| 路径 | 构成概要 | 实际引用情况 | 说明 |
|---|---|---|---|
| `3rdparty/Hungarian/` | `Hungarian.h`（101 行）、`Hungarian.cpp`（510 行） | **全部编译使用** | Cong Ma (2016) C++ 封装实现，文件头标注 BSD 协议（无独立 LICENSE 文件）；被 `CMakeLists.txt:31` 编译、`src/tracker.hpp:2` 引用 |
| `3rdparty/KalmanHyLib/` | 5 个 `.hpp` + `README.md` + `.gitignore`（磁盘占用约 56 KiB；整个 `3rdparty/` 约 84 KiB） | **仅 1 个头文件被引用** | header-only 滤波库（无独立 LICENSE 文件）；当前仅 `extended_kalman_filter.hpp`（235 行，依赖 Eigen3 与 `<ceres/jet.h>`）被 `src/tracker.hpp:3` 包含，其余 4 个头文件未参与构建 |

---

## 四、文件分类总表

| 分类 | 包含路径 | 是否参与当前 C++ 构建 | Git 跟踪状态 |
|---|---|---|---|
| **1. 项目自身源码** | `src/*.cpp`、`src/*.hpp`、`utils/*.hpp` | 是（全部参与） | 已跟踪，工作区干净 |
| **2. 独立辅助脚本** | `web.py` | 否（独立 Python 服务） | 已跟踪，工作区干净 |
| **3. 第三方依赖（vendored）** | `3rdparty/Hungarian/*`、`3rdparty/KalmanHyLib/*` | 部分（`Hungarian.*` 与 `extended_kalman_filter.hpp`） | 已跟踪（普通文件，非 submodule） |
| **4. 构建与工具链配置** | `CMakeLists.txt`、`cmake/FindHikSDK.cmake` | 是 | 已跟踪，工作区干净 |
| **5. 运行配置与运维脚本** | `config.yaml`、`run.sh`、`env.sh`、`setup_service.sh`、`scp.sh`、`format.sh` | 否（构建/运行辅助） | 已跟踪，工作区干净 |
| **6. IDE 与工程元配置** | `.clang-format`、`.gitignore`、`.vscode/`、`.agents/` | 否 | `.clang-format` 已跟踪；`.gitignore` 本地已修改（`M`）；`.vscode/` 已忽略；`.agents/` 空 |
| **7. 测试代码（遗留）** | `test/asio.cpp`、`test/camera.cpp`、`test/toml.cpp` | 否（分别缺旧接口/`uvc.hpp`/`toml++`） | 已跟踪，工作区干净 |
| **8. 遗留/未启用配置与文档** | `README.md`、`.gitmodules`、`cmake/Find{MvSDK,Ort,TensorRT}.cmake`、`toolchain/toolchain-rv1106.cmake` | 否 | 已跟踪，工作区干净 |
| **9. 运行时数据** | `data/log/`、`data/video/` | 否 | 空目录（无文件） |
| **10. 构建产物与缓存** | `bin/vision`、`dist/web/`、`build/`、`compile_commands.json`、`.cache/` | 产物/缓存 | `bin/vision` 与 `dist/web/` 已跟踪；`compile_commands.json` 发生类型变更（`T`）；`build/` 与 `.cache/` 已忽略 |

---

## 五、后续分析优先级

| 优先级 | 建议关注对象 | 原因与下一阶段重点 |
|---|---|---|
| **P0（最先精读）** | `src/main.cpp`、`src/serial_driver.hpp`、`src/thread_safe_queue.hpp`、`config.yaml` | 掌握完整线程拓扑、串口协议帧结构与并发边界，明确 `config.yaml` 生效与失效字段（尤其是 `·  roi:` 与 `tracker.mode`） |
| **P1（紧接着研读）** | `src/hik.hpp`、`setup_service.sh`、`env.sh`、`run.sh`、`CMakeLists.txt` | 理清相机枚举阻塞/断线重连、无头部署方式、目标平台架构差异（x86 vs ARM64 vs ARM32）及构建系统清理点 |
| **P2（接口层理解）** | `src/type.hpp`、`src/detect.hpp`、`src/tracker_mode.hpp`、`src/tracker.hpp`、`utils/recorder.hpp`、`utils/logger.hpp` | 聚焦模块公开接口、数据结构、资源生命周期与日志/录像落盘机制（暂不进入具体算法调优） |
| **P3（决策去留即可）** | `web.py`、`dist/web/`、`test/*`、`cmake/Find{MvSDK,Ort,TensorRT}.cmake`、`toolchain/`、`README.md`、`.gitmodules` | 均为解耦或历史遗留项，只需在后续架构评审时确认是否废弃或迁移，无需投入精读成本 |
| **跳过（无需阅读）** | `build/`、`bin/vision`、`.cache/`、`.vscode/`、`3rdparty/KalmanHyLib/` 未引用头文件 | 属于可重建产物、本地缓存或未启用外部代码，不具备源码学习价值 |
