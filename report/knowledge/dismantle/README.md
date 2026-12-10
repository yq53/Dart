# 旧项目拆解知识导航（`dart_vision_jia`）

> 返回：[共享知识库索引](../README.md) ｜ [report 入口](../../README.md)

## 一、专题范围与限制

- **分析对象**：工作区下的旧视觉项目 `dart_vision_jia/`（Git 分支 `main`，最新提交 `8c41e7c`）。
- **知识定位**：
  - **Phase 1.1**：自顶向下只读工程分析（项目结构、技术栈、构建系统、通用模块职责与边界风险）。
  - **Phase 1.2**：端到端数据流与运行逻辑梳理（相机采集 → 检测 → 跟踪 → 目标选择 → 串口收发全链路、数据结构演变、线程并发依赖与接口协议）。
- **范围限制**：仅作静态源码学习与架构梳理，不修改旧项目源码/配置，不执行编译、运行或算法调优。

---

## 二、专题检索入口

### 2.1 Phase 1.1：工程概览与目录导航

| 检索主题 | 对应文档 | 精确章节入口 |
|---|---|---|
| **工程概览与定位** | `ProjectOverview.md` | [一、项目定位](./ProjectOverview.md#一项目定位) |
| **技术栈与第三方依赖** | `ProjectOverview.md` | [2.1 语言与标准](./ProjectOverview.md#21-语言与标准) · [2.2 第三方依赖分级清点](./ProjectOverview.md#22-第三方依赖分级清点) |
| **构建系统与已知构建问题** | `ProjectOverview.md` | [3.1 构建入口与目标结构](./ProjectOverview.md#31-构建入口与目标结构) · [3.2 已确认的构建工程问题](./ProjectOverview.md#32-已确认的构建工程问题) |
| **软件架构与多线程拓扑** | `ProjectOverview.md` | [4.1 代码组织风格](./ProjectOverview.md#41-代码组织风格) · [4.2 模块与线程数据流拓扑](./ProjectOverview.md#42-模块与线程数据流拓扑) · [4.3 运行生命周期与关键机制](./ProjectOverview.md#43-运行生命周期与关键机制) · [4.4 通用工程架构风险与待关注点](./ProjectOverview.md#44-通用工程架构风险与待关注点基于源码事实) |
| **主要模块职责** | `ProjectOverview.md` | [五、主要软件模块及其职责](./ProjectOverview.md#五主要软件模块及其职责) |
| **配置偏差、遗留差异与待确认问题** | `ProjectOverview.md` | [6.1 已确认事实](./ProjectOverview.md#61-已确认事实重点摘要) · [6.2 合理推断](./ProjectOverview.md#62-合理推断) · [6.3 待确认问题](./ProjectOverview.md#63-待确认问题需后续结合硬件电控原开发者核实) |
| **目录结构与目录职责** | `DirectoryMap.md` | [一、裁剪后的项目目录树](./DirectoryMap.md#一裁剪后的项目目录树) · [二、主要目录职责说明](./DirectoryMap.md#二主要目录职责说明) |
| **主要文件职责明细** | `DirectoryMap.md` | [3.1 项目核心源码](./DirectoryMap.md#31-项目核心源码src-与-utils) · [3.2 构建、配置、部署与辅助文件](./DirectoryMap.md#32-构建配置部署与辅助文件) · [3.3 第三方依赖文件](./DirectoryMap.md#33-第三方依赖文件3rdparty) |
| **文件分类与构建/Git 归属** | `DirectoryMap.md` | [四、文件分类总表](./DirectoryMap.md#四文件分类总表) |
| **后续精读顺序与优先级** | `ProjectOverview.md` / `DirectoryMap.md` | [七、推荐的后续源码阅读顺序](./ProjectOverview.md#七推荐的后续源码阅读顺序) · [五、后续分析优先级](./DirectoryMap.md#五后续分析优先级) |

### 2.2 Phase 1.2：端到端数据流与运行逻辑

| 检索主题 | 对应文档 | 精确章节入口 |
|---|---|---|
| **总体端到端数据流图与数据演变总表** | `DataFlowOverview.md` | [二、总体端到端数据流图](./DataFlowOverview.md#二总体端到端数据流图) · [三、全链路数据形态演变总表](./DataFlowOverview.md#三全链路数据形态演变总表) |
| **启动、主循环与退出核心调用链** | `DataFlowOverview.md` | [四、启动、主循环与退出核心调用链](./DataFlowOverview.md#四启动主循环与退出核心调用链) |
| **核心异常、未使用项、待确认问题与源码阅读路线** | `DataFlowOverview.md` | [五、关键工程发现汇总](./DataFlowOverview.md#五关键工程发现汇总) · [六、待确认问题清单](./DataFlowOverview.md#六待确认问题清单需向学长--电控核实) · [七、建议优先阅读的源码路线](./DataFlowOverview.md#七建议优先阅读的源码路线) |
| **海康相机采集、像素转换与采集异常** | `VisionAndTrackingPipeline.md` | [一、阶段 1：海康相机采集与像素转换](./VisionAndTrackingPipeline.md#一阶段-1海康相机采集与像素转换) |
| **HSV 预处理、轮廓提取与 `GreenLight` 字段** | `VisionAndTrackingPipeline.md` | [二、阶段 2：图像预处理与绿灯候选提取](./VisionAndTrackingPipeline.md#二阶段-2图像预处理与绿灯候选提取) |
| **6D EKF 多目标跟踪、状态机与两处深层缺陷** | `VisionAndTrackingPipeline.md` | [三、阶段 3：多目标卡尔曼跟踪与轨迹生命周期](./VisionAndTrackingPipeline.md#三阶段-3多目标卡尔曼跟踪与轨迹生命周期) · [3.4 已确认的两个跟踪器深层逻辑缺陷](./VisionAndTrackingPipeline.md#34-已确认的两个跟踪器深层逻辑缺陷) |
| **目标选择策略、坐标归一化与 GUI/录像/日志旁路** | `VisionAndTrackingPipeline.md` | [四、阶段 4：目标选择与归一化坐标转换](./VisionAndTrackingPipeline.md#四阶段-4目标选择与归一化坐标转换) · [五、旁路消费：状态叠加、GUI、异步录像与运行日志](./VisionAndTrackingPipeline.md#五旁路消费状态叠加gui异步录像与运行日志) |
| **进程全部线程职责与并行依赖图** | `ConcurrencyAndThreading.md` | [一、全部线程全景与职责表](./ConcurrencyAndThreading.md#一全部线程全景与职责表) · [二、线程并行关系与数据依赖图](./ConcurrencyAndThreading.md#二线程并行关系与数据依赖图) |
| **`ThreadSafeQueue` 机制与 4 条跨线程通道内容** | `ConcurrencyAndThreading.md` | [三、线程间传递机制与队列内容剖析](./ConcurrencyAndThreading.md#三线程间传递机制与队列内容剖析) |
| **共享状态、无锁竞态与退出阻塞盲区** | `ConcurrencyAndThreading.md` | [四、共享状态、同步边界与并发风险清单](./ConcurrencyAndThreading.md#四共享状态同步边界与并发风险清单) |
| **串口参数与 Boost.Asio 断线重连状态机** | `SerialInterfaceProtocol.md` | [一、串口物理参数与 Boost.Asio 驱动状态机](./SerialInterfaceProtocol.md#一串口物理参数与-boostasio-驱动状态机) |
| **8B `SendDartCmdData` 协议与发送调用链** | `SerialInterfaceProtocol.md` | [二、上位机 → 下位机：实际发送的数据与完整调用链](./SerialInterfaceProtocol.md#二上位机--下位机实际发送的数据与完整调用链) |
| **2B `ReceiveFrame` 接收链路与模式切换影响矩阵** | `SerialInterfaceProtocol.md` | [三、下位机 → 上位机：接收数据与反馈控制闭环](./SerialInterfaceProtocol.md#三下位机--上位机接收数据与反馈控制闭环) |
| **实际使用 vs 未使用接口对照与电控待确认项** | `SerialInterfaceProtocol.md` | [四、实际使用接口 vs 仅定义未使用/遗留接口对照表](./SerialInterfaceProtocol.md#四实际使用接口-vs-仅定义未使用遗留接口对照表) · [五、待向电控 / 学长确认的接口问题](./SerialInterfaceProtocol.md#五待向电控--学长确认的接口问题) |

---

## 三、现有文档与建议阅读顺序

1. [ProjectOverview.md](./ProjectOverview.md) — Phase 1.1：先建立整体工程视图、技术依赖、构建现状与目录定位。
2. [DirectoryMap.md](./DirectoryMap.md) — Phase 1.1：对照目录树、逐文件说明与 P0–P3 阅读优先级。
3. [DataFlowOverview.md](./DataFlowOverview.md) — Phase 1.2 总览：串联相机到串口的端到端数据流图、演变总表、生命周期调用链与关键发现。
4. [VisionAndTrackingPipeline.md](./VisionAndTrackingPipeline.md) — Phase 1.2 专题：深入图像采集、HSV 检测、6D EKF 跟踪、目标选择与旁路消费。
5. [ConcurrencyAndThreading.md](./ConcurrencyAndThreading.md) — Phase 1.2 专题：深入 4~5 个线程的并行关系、队列机制、无锁竞态与退出等待边界。
6. [SerialInterfaceProtocol.md](./SerialInterfaceProtocol.md) — Phase 1.2 专题：深入 8B 发送帧、2B 接收帧、坐标系单位、重连状态机与电控待确认项。
