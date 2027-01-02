# obsfx/trekker

⭐ 89 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/obsfx/trekker) · [官网](https://omercan.io/trekker) · 个人维护

**为 AI 编码 agent 提供本地任务/议题追踪的 CLI**

一个面向 AI 编码 agent 的轻量 CLI 议题追踪器：任务、epic、依赖与评论存储在项目内的 SQLite 文件中，无托管服务与账号。提供 `trekker serve` 本地 Web 看板（支持拖拽、过滤、内联编辑与实时更新）、TUI 紧凑视图，以及供 agent 调用的完整命令集；搜索为全文匹配而非语义匹配。通过 Claude Code / Codex 插件教会 agent 先搜索、保持单任务进行中并在关闭任务前留摘要。数据全部落盘于 `.trekker/trekker.db`，可多 agent 并发写入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务、epic、依赖与评论存入项目内 SQLite 文件，无托管服务
- 提供 Claude Code 与 Codex 插件，直接运行 CLI，无 MCP 服务器
- 本地 Web 看板支持拖拽、过滤与 agent 操作的实时更新，每次加载 50 行
- 支持 TOON 输出格式以降低 agent 的 token 消耗

## 适用场景

- 让编码 agent 跨会话接续任务，读取与更新任务清单
- 在本地看板观察多个 agent 的进展并随时介入
- 为大型项目维护任务依赖与优先级，查看阻塞关系

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A small CLI issue tracker for AI coding agents. Tasks, epics, dependencies, and comments go into a SQLite file in yo
> L9: Coding agents forget everything between sessions. Give them a task list they can read and update and they stay on tr
> L41: **Claude Code**

## 星数曲线

```mermaid
xychart-beta
    title "obsfx/trekker 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 87 --> 91
    line [88, 90, 89, 90, 89, 89]
```

2026-12-04 88 → 2027-01-02 89（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8d74792ca37c` · [字段定义](../../DATASET.md)*
