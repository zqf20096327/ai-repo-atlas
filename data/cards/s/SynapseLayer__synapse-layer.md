# SynapseLayer/synapse-layer

⭐ 16 · Python · Apache-2.0 · 推送 2026-11-04 · [GitHub](https://github.com/SynapseLayer/synapse-layer) · [官网](https://synapselayer.org) · 组织维护

**为 AI agent 提供加密持久化记忆的 MCP 基础设施**

面向 AI agent 与助手的持久化记忆层：记忆以 AES-256-GCM 加密存储，经 pgvector HNSW 索引实现语义检索，通过 MCP JSON-RPC 接口对外暴露。提供 Python SDK 与托管 Forge 云端两种模式，公开包含客户端与本地引擎，Forge 增加组织、项目、策略与审计。支持跨 agent 记忆（在一个 agent 保存、另一个召回），13 个 MCP 工具覆盖记忆写入、召回、反馈与移交，采用 header-first 令牌认证，Apache-2.0 许可。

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

- AES-256-GCM 静态加密与 HMAC-SHA-256 完整性校验
- pgvector HNSW 语义索引与信任加权召回（Trust Quotient）
- 跨 agent 记忆：在一个 agent 保存、另一个召回
- 13 个 MCP 工具：记忆写入、语义召回、反馈循环、agent 移交

## 适用场景

- 为助手持久保存用户偏好、事实与历史决策
- 在多个 agent 间传递并延续上下文
- 为 MCP 客户端（Claude Desktop、Cursor 等）接入受管记忆层
- 团队生产 agent 的结构化上下文与可检索运维记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Synapse Layer is open-source persistent memory infrastructure for AI agents and assistants. Memories are encrypted a
> L57: |⚡ **MCP-native**|Any MCP-compatible agent|

## 星数曲线

```mermaid
xychart-beta
    title "SynapseLayer/synapse-layer 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16]
```

2026-12-01 14 → 2026-12-30 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `0903b769a039` · [字段定义](../../DATASET.md)*
