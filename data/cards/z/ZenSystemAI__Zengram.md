# ZenSystemAI/Zengram

⭐ 64 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/ZenSystemAI/Zengram) · [官网](https://zensystem.ai) · 组织维护

**为多 agent 系统提供跨机器共享记忆的 MCP 服务器**

基于单一 Postgres（pgvector）存储的多 agent 共享记忆服务：记忆分 event/fact/status/decision 四种类型，各有生命周期与变更语义；检索并行跑向量、全文、实体图三条路径，用加权 RRF 融合，可选 cross-encoder 重排。面向同时运行多个 AI agent（如 Claude Code 与自主 agent）的开发者，通过 MCP 服务器、Claude Code Skills、Bash CLI 与 REST API 四种适配器接入；README 声明 LongMemEval 检索准确率 98.4%，并给出与 Mem0、Letta 等的功能对比表。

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

- 四类类型化记忆（event/fact/status/decision）各自带衰减与变更语义
- 向量+全文+实体图多路检索，RRF 融合，可选 /rerank 端点重排
- 跨 agent 简报与多 agent 独立观察记录（observed_by）
- 存储前自动脱敏 API key/JWT/密码等凭证

## 适用场景

- 让笔记本上的 Claude Code 与服务器上的自主 agent 共享记忆
- 多个 agent 之间互相同步发现的事实与决策
- 自托管多 agent 系统的长期记忆后端

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Shared memory for multi-agent AI systems.
> L107: ### MCP Server (Claude Code, Cursor, Windsurf)
> L18:  MCP

## 星数曲线

```mermaid
xychart-beta
    title "ZenSystemAI/Zengram 星数(近 2 点)"
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-11-02 64 → 2026-12-05 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `376a91d21258` · [字段定义](../../DATASET.md)*
