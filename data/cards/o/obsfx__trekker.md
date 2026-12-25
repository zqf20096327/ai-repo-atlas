# obsfx/trekker

⭐ 90 · TypeScript · MIT · 推送 2026-10-30 · [GitHub](https://github.com/obsfx/trekker) · [官网](https://omercan.io/trekker) · 个人维护

**为 AI 编码 agent 提供本地任务与 issue 跟踪的 CLI 工具**

Trekker 是一个面向 AI 编码 agent 的小型 CLI issue 跟踪器：任务、epic、依赖与评论存入项目内的 SQLite 文件，`trekker serve` 在本地打开看板网页 UI，无托管服务与账号。它提供 Claude Code 与 Codex 的官方插件，教 agent 先搜索再开工、保持单任务进行、关单前留总结；插件直接调用 trekker CLI，不含 MCP server。搜索为全文匹配而非语义检索；搜索每个词都必须命中。运行依赖 Bun 运行时。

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

- 任务/epic/依赖/评论存储于项目内单个 SQLite 文件
- 提供 Claude Code 与 Codex 插件，通过 CLI 直接调用
- --toon 输出格式比 JSON 消耗更少 token
- 本地 web 看板支持拖拽、筛选与 agent 操作的实时更新

## 适用场景

- 让 AI 编码 agent 在多次会话间保留任务状态与交接备注
- 跟踪被多个 agent 并行处理的任务阻塞关系
- 本地查看 agent 的任务进展并手动介入调整

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A small CLI issue tracker for AI coding agents. Tasks, epics, dependencies, and comments go into a SQLite file in yo
> L9: Coding agents forget everything between sessions. Give them a task list they can read and update and they stay on tr
> L57: The plugins teach the agent to search before it starts, keep one task in progress, and leave a summary before closi

## 星数曲线

```mermaid
xychart-beta
    title "obsfx/trekker 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-09", "2026-12-21", "2026-12-25"]
    y-axis "stars" 87 --> 91
    line [88, 90, 89, 90, 90]
```

2026-11-26 88 → 2026-12-25 90（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d9ffc72a28a0` · [字段定义](../../DATASET.md)*
