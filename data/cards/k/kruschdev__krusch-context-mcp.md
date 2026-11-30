# kruschdev/krusch-context-mcp

⭐ 83 · JavaScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/kruschdev/krusch-context-mcp) · [官网](https://krusch.dev) · 个人维护

**给 AI 编码 agent 提供跨会话持久记忆的 MCP 服务器**

面向 Cursor、Claude Code、Windsurf、Antigravity 等 AI 编码 agent 的 MCP 记忆服务器，通过 5 个动词（retrieve/remember/revise/nudge/health）在会话间保存架构决策、不变量、经验与缺陷诊断。内置近重复检测（相似度≥0.85）、失效规则血缘追踪、SHA-256 行跨度溯源与漂移自愈。默认用 node:sqlite 离线运行（关键词提取+启发式索引），可选 Ollama/OpenRouter 嵌入与 PostgreSQL/pgvector。自报 LoCoMo 90.26% 等基准，无第三方复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 5 个 MCP 动词构成的 agent 记忆读写与审计循环
- SHA-256 行跨度溯源，代码移动时自动修复行号或标记 [DRIFTED]
- 闭式分类（decision/invariant/bug/lesson/blocker）防记忆污染
- 默认零 GPU 零 API key 的 100% 本地离线模式

## 适用场景

- 让编码 agent 跨会话记住项目架构决策与规则
- 提交前用 nudge 校验 diff 是否违反项目不变量
- 多机多 agent 集中共享项目记忆（Postgres 模式）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **Krusch Context MCP** gives AI coding agents (Cursor, Claude Code, Windsurf, Antigravity) persistent working memor
> L74: ## 🛠️ The 5-Verb Agent Loop
> L114: * **Zero-GPU Default**: If neither Ollama nor an API key is present, the engine runs 100% offline using determinis

## 星数曲线

```mermaid
xychart-beta
    title "kruschdev/krusch-context-mcp 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-30"]
    y-axis "stars" 75 --> 84
    line [82, 83, 82, 76, 82, 83, 83]
```

2026-10-28 82 → 2026-11-30 83（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0da8a3e75006` · [字段定义](../../DATASET.md)*
