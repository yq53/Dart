# 旧项目拆解知识导航（`dart_vision_jia`）

> 返回：[共享知识库索引](../README.md) ｜ [report 入口](../../README.md)

## 一、专题范围与限制

- **分析对象**：工作区下的旧视觉项目 `dart_vision_jia/`（Git 分支 `main`，最新提交 `8c41e7c`）。
- **知识定位**：Phase 1.1 自顶向下只读工程分析，聚焦项目结构、技术栈、构建系统、通用模块职责与边界风险。
- **范围限制**：不包含面向实际瞄准、发射或制导的算法分析、推导与调优；未执行编译、运行或硬件联调。

---

## 二、专题检索入口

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

---

## 三、现有文档与建议阅读顺序

1. [ProjectOverview.md](./ProjectOverview.md) — 先建立整体工程视图、技术依赖、构建现状、多线程拓扑与待确认问题清单。
2. [DirectoryMap.md](./DirectoryMap.md) — 再对照目录树、逐文件说明与 P0–P3 优先级定位下一阶段需要精读的文件。
