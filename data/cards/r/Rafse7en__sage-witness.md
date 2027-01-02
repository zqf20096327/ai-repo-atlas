# Rafse7en/sage-witness

⭐ 25 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Rafse7en/sage-witness) · 组织维护

**为 AI agent 提供带置信度衰减与矛盾追踪的记忆层**

面向 AI agent 的分层记忆库：每条记忆记录来源、置信度、衰减时钟与矛盾链接，agent 可查询某条记忆是否仍然成立。核心机制包括按错误代价分层的裸判定日志、仅在模型自身置信度低时才查询的 assuredness 门控、指数置信度衰减（半衰期可按层级/类别覆盖）、双向矛盾链接且不覆盖旧记录。纯 Python 标准库实现、无嵌入与向量数据库、模型无关，提供 MCP 服务器（10 个工具）、agent skill 文件与 Python 库三种接入方式，本地 SQLite 存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条记忆带来源、置信度与衰减时钟，可回答“这条还成立吗”
- 矛盾声明双向链接、保留旧凭据，不覆盖不删除
- 零依赖：纯 Python 标准库，无嵌入/向量库/网络调用
- 提供 10 工具 MCP 服务器、SKILL.md agent 技能与 Python 库 API

## 适用场景

- 让 agent 在行动前核验记忆是否已被新来源推翻
- 为 agent 记忆加入讽刺检测与自我回声写入拦截
- 本地 GGUF 模型跨会话使用可追溯的记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Memory for AI agents that carries its own doubt.** Every memory is stamped with its source, its calibrated confide
> L40: All layers share the same epistemic discipline (source receipts, explicit contradictions, zero embeddings, Python s
> L79: Client config (Claude Code, Cursor, Windsurf, Cline, and other MCP clients):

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4b92965bd178` · [字段定义](../../DATASET.md)*
