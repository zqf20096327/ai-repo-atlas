# getsynkora/synkora-ai

⭐ 65 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/getsynkora/synkora-ai) · [官网](https://synkora.ai) · 组织维护

**自托管 AI agent 平台：构建、部署并管理多渠道 AI 队友**

自托管的 AI agent 平台，提供 Web UI、多租户工作区、RAG 知识库（Qdrant/Pinecone/Elasticsearch）、50+ 工具集成、MCP 服务器接入、HITL 审批门、计划任务与计费配额。Agent 可部署到 Slack、WhatsApp、Teams、Telegram、网页挂件与 REST API。LLM 通过 LiteLLM 接入多 provider，用户使用自己的密钥；内置 prompt 缓存、响应缓存、模型路由与 Batch API 等成本优化机制。技术栈为 FastAPI + PostgreSQL/pgvector + Redis + Next.js，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多渠道部署：Slack/WhatsApp/Teams/Telegram/网页挂件/REST API
- 多租户隔离：每租户独立 API key、配额与模型配置
- 成本优化五机制：prompt 缓存、Redis 响应缓存（6 道正确性门）、成本路由、Batch API
- Langfuse LLM 可观测性与 Langfuse 追踪集成

## 适用场景

- 在企业自有服务器上搭建客服/工程/营销 agent 并接入 IM 渠道
- 对数据仓库做自然语言查询并生成自动化报告
- 团队需要 HITL 审批与多租户配额的内部 agent 平台
- 希望用自有 LLM 密钥、无厂商锁定的 agent 部署

## 场景标签

`Agent 框架` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L30: Web UI, multi-tenant workspaces, RAG knowledge bases, 50+ tool integrations, multi-channel deployment, billing, sch
> L45: - **Platform, not a framework** — No infrastructure code to write. Deploy agents from a web UI or REST API in minut
> L98: - **Multi-Provider LLM Support**: OpenAI, Anthropic, Google, and more via LiteLLM — use your own keys

## 星数曲线

```mermaid
xychart-beta
    title "getsynkora/synkora-ai 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-12-06", "2026-12-15", "2026-12-18"]
    y-axis "stars" 58 --> 66
    line [59, 60, 61, 63, 64, 65, 65]
```

2026-11-19 59 → 2026-12-18 65（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5b37edf3c2ae` · [字段定义](../../DATASET.md)*
