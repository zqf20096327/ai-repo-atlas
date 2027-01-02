# Rafse7en/sage-witness

⭐ 25 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Rafse7en/sage-witness) · 组织维护

**给 AI Agent 用的带溯源与置信度衰减的记忆层**

为 AI Agent 提供本地记忆层：每条记忆记录来源、校准置信度、衰减时钟与矛盾链接，支持询问"这条是否仍为真"并返回状态（active/contradicted/stale/superseded）。核心机制包括按错误代价分层的裸判定日志、 assuredness 门控查询、指数置信度衰减（默认半衰期 30 天）与显式双向矛盾链接。仅用 Python 标准库实现（Python 3.10+），无嵌入与向量库，通过 pip 安装，含 MCP 服务器（10 个工具）、agent skill 与本地 GGUF 模型配对示例。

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

- 记忆带来源、置信度衰减与矛盾链接，可查询是否仍为真
- 零嵌入、零向量库、仅用 Python 标准库，本地 SQLite/JSON 存储
- 统一 10 工具 MCP 服务器，兼容 Claude Code/Cursor 等客户端
- 提供可复现基准对比脚本与本地 GGUF 配对示例

## 适用场景

- 为本地运行的 LLM Agent 添加带时效校验的记忆
- 防止 Agent 回忆过期事实并自信地执行过时操作
- 用 MCP 客户端接入记忆查询与矛盾标记工具

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Memory for AI agents that carries its own doubt.** Every memory is stamped with its source, its calibrated confide
> L40: All layers share the same epistemic discipline (source receipts, explicit contradictions, zero embeddings, Python s
> L88: **10 unified MCP tools exposed:**

## 星数曲线

```mermaid
xychart-beta
    title "Rafse7en/sage-witness 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 17 --> 26
    line [18, 21, 24, 25, 25]
```

2026-12-27 18 → 2027-01-02 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e11c38c7195a` · [字段定义](../../DATASET.md)*
