# Cognipeer/console

⭐ 27 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Cognipeer/console) · [官网](https://docs.cognipeer.com/console/) · 组织维护

**自托管 AI 网关与控制平面：路由、RAG、MCP 与治理**

面向多租户团队的自托管 AI 网关与控制平面：提供 OpenAI 兼容的 chat/embeddings/batch/moderations 路由，支持 fallback 链与配额限流；内置 RAG 知识引擎（文档摄取、分块、嵌入、检索、OCR、rerank）、MCP Hub、浏览器自动化、A2A 发布；可观测性覆盖 agent tracing（OTLP/OpenTelemetry 导出）、评测与监控告警；治理层由 Cedar 策略引擎统一决策授权，含 guardrails、红队探测与审计日志。默认 SQLite 零外部依赖，亦支持 MongoDB/Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容网关，支持多提供商与 fallback 路由、配额限流
- RAG 知识引擎：摄取、分块、嵌入、检索、OCR、rerank、语义记忆
- MCP Hub 托管与发现 MCP 服务器，A2A 协议发布 agent
- Cedar 策略引擎统一授权，PII 检测、guardrails、OWASP LLM Top 10 红队探测

## 适用场景

- 为团队搭建统一的 LLM 接入网关并控制成本与配额
- 自托管管理企业知识库与 RAG 检索
- 对多租户 AI 应用做权限、审计与安全治理
- 追踪与评测 agent 的调用链路

## 场景标签

`模型网关` `RAG` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Self-hosted, open-source AI gateway and control plane: OpenAI-compatible LLM routing, RAG, an MCP hub, guardrails 
> L21: - **LLM Gateway** — OpenAI-compatible chat completions, embeddings, batch, and moderations across OpenAI, Anthropic
> L45: - **Authorization Engine** — Roles, group grants, project permissions and API token scopes are decided by one polic

## 星数曲线

```mermaid
xychart-beta
    title "Cognipeer/console 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-03", "2026-12-18", "2026-12-23"]
    y-axis "stars" 26 --> 30
    line [28, 29, 28, 27, 27]
```

2026-11-24 28 → 2026-12-23 27（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6f64db448384` · [字段定义](../../DATASET.md)*
