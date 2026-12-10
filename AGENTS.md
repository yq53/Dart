# RM 2027 镖架软件项目 Agent 规范

工作区 `/home/yq/my_project/Dart` 为 RoboMaster 2027 镖架软件项目（C++/视觉/嵌入式），适用于全部单 Agent 与多 Agent 协作任务。

## 1. 硬性边界

- `report/knowledge/`：Agent 维护的共享项目知识库，新增/移动/删除文档须同步更新各级 `README.md` 索引。
- `report/notes/`：用户个人笔记，**未经用户明确授权严禁修改、创建或删除**；其中想法与推测不得直接视为已确认工程事实。
- `dart_vision_jia/`：上一赛季旧项目（含独立 `.git`），非开发修改任务中保持只读，须与外层仓库严格区分。
- `飞镖发射架、.zip`：机械 CAD 资料，未经明确指令不得解压或修改。
- 禁止修改全局 Agent 配置及 `~/.agents/team.md`。

## 2. 上下文检索与知识严谨性

- **渐进式按需检索**：从 `report/knowledge/README.md` → 分类 `README.md` → 章节锚点定位，**禁止默认通读整个知识库**。
- **源码与事实优先**：与当前源码冲突时以实际源码为准；有写权限的任务同步修正知识库，只读任务在报告中标出冲突。
- **去重与分级**：明确区分**已确认事实**、**合理推断**与**待确认问题**；源码证据提供路径、符号与必要行号；不在索引与正文间重复存储相同内容。
- **写前先搜**：写新函数、新规则前，先搜项目里有没有现成的。

## 3. Git 硬红线与提交钩子

- **严禁无差别暂存**：禁止使用 `git add .`，须按任务范围显式暂存文件。
- **提交与历史保护**：提交前必须经用户明确批准；禁止未经批准执行 `git commit`、`git push`、`git init` 或任何重写历史操作（`reset`/`rebase`/`amend`/`force-push`）；批准本地 Commit 不等于批准 Push。
- **Worker / Reviewer 不得独立提交**，由主 Agent 统一检查、审查并按 7 项审批清单向用户申请。
- **文件大小拦截**：提交被 `.githooks/pre-commit`（单文件超过 20,000 字节，按 4 字节约估 1 token，约 5,000 token）拒绝时，照报错按功能拆文件再提交。
- 完整 Git 上下文读取、任务前后检查、Conventional Commits 与 7 项审批流程见 `report/knowledge/git-workflow.md`。

## 4. 关键路标

- 文档中心入口：`report/README.md`
- 共享知识库总索引：`report/knowledge/README.md`
- 旧项目拆解导航：`report/knowledge/dismantle/README.md`
- Git 协作与审批细则：`report/knowledge/git-workflow.md`
