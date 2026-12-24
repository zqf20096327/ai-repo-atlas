# oracle/locus

⭐ 29 · Python · UPL-1.0 · 推送 2026-12-24 · [GitHub](https://github.com/oracle/locus) · [官网](https://locusagents.ai/) · 组织维护

**生产级多 Agent 编排 SDK：为关键动作前置准入门控**

Oracle 开源的 Python 多 Agent 编排 SDK（UPL-1.0），以单一 Agent 类提供八种组合形态（管道、编排器、群集、交接、状态图、辩论、A2A、DeepAgent）。核心机制是在每个关键动作前设置 admit() 准入门，基于哈希链审计轨迹，支持人工审批；附带沙箱化编码工具、MCP 客户端/服务端、检查点、护栏、OpenTelemetry 可观测与回归测试。另提供终端编码代理 Locus Code，可读取代码库并生成基于该 SDK 的 Agent。Python 3.11–3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | UPL-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- admit() 准入门：允许、留人审批或拒绝，哈希链审计轨迹
- 八种多 Agent 形态复用同一 Agent 类与事件流
- OCI Generative AI 与 Oracle Database 26ai 原生集成（向量、线程、记忆）
- 支持 MCP 工具接入与 A2A 协议

## 适用场景

- 退款、部署、权限授予等需人工审批的 Agent 流程
- 用本地模型（无 API key）运行多 Agent 工作流
- 基于自有文档在 Oracle Database 26ai 上做 RAG
- 为编码 Agent 提供沙箱并拦截高危命令

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L56: - **The agentic harness.** Tools, memory, RAG,
> L62:  orchestrator, swarm, handoff, graphs, debate, A2A, each running the same `Agent`.
> L230: - **Model providers.** `oci:`, `openai:` and

## 星数曲线

```mermaid
xychart-beta
    title "oracle/locus 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 20 --> 30
    line [21, 22, 24, 25, 26, 28, 29, 29]
```

2026-12-09 21 → 2026-12-24 29（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `0f642dfe94b6` · [字段定义](../../DATASET.md)*
