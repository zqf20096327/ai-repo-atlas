# ZenSystemAI/Zengram

⭐ 64 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ZenSystemAI/Zengram) · [官网](https://zensystem.ai) · 组织维护

**为多 AI Agent 提供跨机器共享记忆的 MCP 服务**

基于单一 Postgres（pgvector + 结构化表）的多 Agent 共享记忆系统：记忆分事件/事实/状态/决策四类，各自有生命周期与衰减规则；检索并行跑向量、全文、实体图三条路径并以加权 RRF 融合，可选 cross-encoder 重排，支持跨 Agent 简报、多 Agent 佐证记录、凭据自动脱敏与 LLM 后台整合去重。以 MCP Server、Claude Code Skills、Bash CLI 和 REST API 形式接入，要求 Node 20+ 与 Postgres。作者自述在 LongMemEval 上检索准确率 98.4%。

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

- 四类类型化记忆（事件/事实/状态/决策）各有生命周期与变更语义
- 向量+全文+实体图多路径检索，加权 RRF 融合，可选重排
- 跨 Agent 简报与佐证记录（observed_by），凭据自动脱敏
- 13 个工具的 MCP Server，支持 Claude Code/Cursor/Windsurf

## 适用场景

- 让笔记本上的开发助手与服务器上的自主 Agent 共享记忆
- 多个 Agent 会话间同步进展并互相佐证事实
- 自托管部署一套无需独立向量服务的 Agent 记忆层

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Shared memory for multi-agent AI systems.
> L43: Every memory lives in a single Postgres database: **pgvector** (HNSW) for semantic vector search and structured tab
> L107: ### MCP Server (Claude Code, Cursor, Windsurf)

## 星数曲线

```mermaid
xychart-beta
    title "ZenSystemAI/Zengram 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-11-20 64 → 2026-12-19 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4ecbfba2ec3a` · [字段定义](../../DATASET.md)*
