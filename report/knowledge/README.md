# 共享项目知识库索引（`report/knowledge/`）

> 返回：[report 入口](../README.md) ｜ 检索与维护规范：[AGENTS.md](../../AGENTS.md)

当前知识基线：旧项目 `dart_vision_jia/`（`main@8c41e7c`）Phase 1.1 工程概览 + Phase 1.2 端到端数据流与运行逻辑梳理 + 项目 Git 协作规范。机械 CAD 压缩包 `飞镖发射架、.zip`（2026-11-22 基线）暂未解压与分析。

## 一、按需检索表

| 想了解的信息 | 目标文档 | 定位章节与锚点 | 适用版本 / 限制说明 |
|---|---|---|---|
| Git 上下文读取、7 项提交审批清单、权限红线与提交前钩子启用 | `git-workflow.md` | [一、仓库边界与上下文读取](./git-workflow.md#一仓库边界与上下文读取) / [三、提交人工审批流程](./git-workflow.md#三提交人工审批流程) / [五、文件大小提交前钩子](./git-workflow.md#五文件大小提交前钩子githookspre-commit) | 适用于当前工作区所有 Agent 协作任务 |
| 旧项目整体定位、运行形态与 Git 提交区间 | `dismantle/ProjectOverview.md` | [一、项目定位](./dismantle/ProjectOverview.md#一项目定位) | 基于 `dart_vision_jia` `main@8c41e7c` 静态只读分析 |
| 语言标准与第三方依赖分级（实际调用 / 仅进入链接 / 遗留） | `dismantle/ProjectOverview.md` | [二、技术栈与依赖](./dismantle/ProjectOverview.md#二技术栈与依赖) | 细分子节索引见 [dismantle/README.md](./dismantle/README.md) |
| CMake 构建入口、目标结构与已确认构建问题 | `dismantle/ProjectOverview.md` | [三、构建系统概述](./dismantle/ProjectOverview.md#三构建系统概述) | 未执行实际编译；细分子节索引见 [dismantle/README.md](./dismantle/README.md) |
| 代码组织风格、多线程数据流拓扑（Mermaid 图）、生命周期与并发风险 | `dismantle/ProjectOverview.md` | [四、通用软件架构概述](./dismantle/ProjectOverview.md#四通用软件架构概述) | 拓扑图与风险细分子节见 [dismantle/README.md](./dismantle/README.md) |
| 各主要软件模块（主控、相机、队列、检测、跟踪、串口、录像、日志、Web）工程职责 | `dismantle/ProjectOverview.md` | [五、主要软件模块及其职责](./dismantle/ProjectOverview.md#五主要软件模块及其职责) | 仅工程接口与职责边界，不含算法推导与调优 |
| 已确认配置偏差、遗留文档差异、合理推断与待确认问题 | `dismantle/ProjectOverview.md` | [六、已确认信息、合理推断与待确认问题](./dismantle/ProjectOverview.md#六已确认信息合理推断与待确认问题) | 事实 / 推断 / 待确认分节入口见 [dismantle/README.md](./dismantle/README.md) |
| 下一阶段（Phase 1.2）源码精读顺序 | `dismantle/ProjectOverview.md` | [七、推荐的后续源码阅读顺序](./dismantle/ProjectOverview.md#七推荐的后续源码阅读顺序) | 按运行骨架 → 外设配置 → 模块接口 → 运维遗留排序 |
| 项目裁剪目录树与各级目录职责 | `dismantle/DirectoryMap.md` | [一、裁剪后的项目目录树](./dismantle/DirectoryMap.md#一裁剪后的项目目录树) / [二、主要目录职责说明](./dismantle/DirectoryMap.md#二主要目录职责说明) | 缓存、产物与大型内部目录已裁剪，大小按 `du -sh` 统计 |
| 单个源码、脚本、配置、测试与第三方库文件职责 | `dismantle/DirectoryMap.md` | [三、主要文件简要说明](./dismantle/DirectoryMap.md#三主要文件简要说明) | 源码 / 运维 / 第三方细分入口见 [dismantle/README.md](./dismantle/README.md) |
| 源码 / 依赖 / 配置 / 测试 / 产物 / 缓存的 10 类归属划分 | `dismantle/DirectoryMap.md` | [四、文件分类总表](./dismantle/DirectoryMap.md#四文件分类总表) | 标注是否参与当前 C++ 构建及 Git 跟踪状态 |
| 按 P0–P3 分级的文件阅读与跳过优先级 | `dismantle/DirectoryMap.md` | [五、后续分析优先级](./dismantle/DirectoryMap.md#五后续分析优先级) | 指导后续精读范围，避免误读缓存与遗留产物 |
| 旧项目端到端数据流图、全链路数据演变总表、生命周期调用链与关键缺陷汇总 | `dismantle/DataFlowOverview.md` | [二、总体端到端数据流图](./dismantle/DataFlowOverview.md#二总体端到端数据流图) / [三、全链路数据形态演变总表](./dismantle/DataFlowOverview.md#三全链路数据形态演变总表) / [五、关键工程发现汇总](./dismantle/DataFlowOverview.md#五关键工程发现汇总) | Phase 1.2 总览入口，含完整待确认问题与源码精读路线 |
| 相机取图、HSV 检测、6D EKF 多目标跟踪、目标选择、归一化与录像/GUI 旁路 | `dismantle/VisionAndTrackingPipeline.md` | [一、阶段 1：海康相机采集](./dismantle/VisionAndTrackingPipeline.md#一阶段-1海康相机采集与像素转换) / [三、阶段 3：多目标卡尔曼跟踪](./dismantle/VisionAndTrackingPipeline.md#三阶段-3多目标卡尔曼跟踪与轨迹生命周期) / [3.4 跟踪器深层缺陷](./dismantle/VisionAndTrackingPipeline.md#34-已确认的两个跟踪器深层逻辑缺陷) | 逐阶段说明输入/处理/字段变化/输出与两处已确认跟踪逻辑缺陷 |
| 全部 4~5 个线程职责、并行依赖图、`ThreadSafeQueue` 与无锁并发风险 | `dismantle/ConcurrencyAndThreading.md` | [一、全部线程全景与职责表](./dismantle/ConcurrencyAndThreading.md#一全部线程全景与职责表) / [三、线程间传递机制](./dismantle/ConcurrencyAndThreading.md#三线程间传递机制与队列内容剖析) / [四、并发风险清单](./dismantle/ConcurrencyAndThreading.md#四共享状态同步边界与并发风险清单) | 涵盖串口回调无锁竞态、全局 HSV 竞态与退出阻塞盲区 |
| 8B `SendDartCmdData` 发送链、2B `ReceiveFrame` 模式闭环与 Boost.Asio 重连 | `dismantle/SerialInterfaceProtocol.md` | [二、上位机 → 下位机发送链](./dismantle/SerialInterfaceProtocol.md#二上位机--下位机实际发送的数据与完整调用链) / [三、下位机 → 上位机反馈闭环](./dismantle/SerialInterfaceProtocol.md#三下位机--上位机接收数据与反馈控制闭环) / [四、实际使用 vs 未使用接口](./dismantle/SerialInterfaceProtocol.md#四实际使用接口-vs-仅定义未使用遗留接口对照表) | 严格区分实际发送/接收与未使用的结构体、字段及废弃测试 API |

## 二、知识文档与分类目录

| 路径 | 说明 | 入口 |
|---|---|---|
| `git-workflow.md` | Git 上下文读取、版本管理与 7 项人工审批细则 | [git-workflow.md](./git-workflow.md) |
| `dismantle/` | 上一赛季旧视觉项目 `dart_vision_jia/` 的自顶向下拆解与目录导航 | [dismantle/README.md](./dismantle/README.md) |
