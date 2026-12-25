# qxbao/bint

⭐ 4 · Go · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/qxbao/bint) · 个人维护

**给 coding agent 的元调度层：派任务、核验、沉淀知识**

以 Go 编写的 CLI 与终端 TUI，作为 Claude Code、Codex、Antigravity、omp 之上的统一协调层：为各 harness 统一发布配置、skill、hook 与 MCP gateway；每个任务带路径范围、验收标准与核验命令，经请求→实现→review 流程在独立 worktree 并行执行。运行记录写入 SQLite，知识条目附 文件:行 证据并由人工审核后发布到 AGENTS.md/CLAUDE.md，经 FTS5 Context Engine 与 MCP server 提供给 agent；知识/skill 的演进仅在独立验证集对比通过后应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一配置多 harness，按角色分配模型（如 Claude 规划、Codex 写码）
- 任务级验收标准与受影响测试选择（bgraph 依赖图），done 时自动提交
- 带证据的知识库：candidate→人工审核→发布，证据变更标记 stale
- 从 Git 历史构造评估任务，隔离副本上对比 none/minimal/bint 变体

## 适用场景

- 在同一仓库中并行运行多个 coding agent 账号或 harness
- 给 agent 交任务时保留人工审批关卡与可核验证据
- 沉淀项目规则与易错点供 agent 后续会话复用
- 量化比较不同配置下 agent 完成率、成本与耗时

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: **Bint** là **meta-harness và trình quản lý tác vụ** cho coding agent. Thay vì thay thế Claude Code, Codex, Antigra
> L27: omp, Bint đứng trên chúng như một lớp điều phối chung (CLI + giao diện terminal):

## 星数曲线

```mermaid
xychart-beta
    title "qxbao/bint 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-12 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `59e838126b4b` · [字段定义](../../DATASET.md)*
