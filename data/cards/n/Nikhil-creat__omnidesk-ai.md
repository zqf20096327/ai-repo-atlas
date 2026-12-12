# Nikhil-creat/omnidesk-ai

⭐ 4 · HTML · MIT · 推送 2026-11-13 · [GitHub](https://github.com/Nikhil-creat/omnidesk-ai) · [官网](https://omnidesk-ai-nu.vercel.app/) · 个人维护

**自托管全渠道 AI 客服平台，含智能分诊与混合 RAG**

开源自托管的全渠道 AI 客服平台，仿照 Chatwoot 构建。技术栈包括 Supabase（Auth + Postgres + pgvector + Realtime，多租户 RLS）、Vercel serverless API、vanilla-JS 客服工作台和可嵌入的 widget.js。核心机制：/api/chat 与 /api/triage 采用 Groq 优先、Gemini 兜底的自动模型网关，规则引擎作为最后手段；内置按 IP 限流、PII 掩码、不可信输入提示隔离；platform/ 目录提供 FastAPI ai-engine（HMAC、注入防护、RRF 合并、置信度转人工）与 Postgres 16 + pgvector 的 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Groq 优先 + Gemini 兜底的自动模型检测网关，规则引擎兜底
- 混合 RAG：pgvector 向量检索 + RRF 合并 + 置信度转人工
- 内置按 IP 限流、PII 掩码与提示注入隔离
- FastAPI ai-engine 通过 Docker Compose 一键部署

## 适用场景

- 替代商业客服工具，自托管全渠道客服系统
- 为客户消息做 AI 分诊并自动回答
- 在客服平台中嵌入图像质检能力

## 场景标签

`聊天机器人` `RAG` `模型网关` `图像视频处理` · 领域:Agent 开发

## 证据(README 行号)

> L5: Open-source, self-hosted omnichannel AI support platform, modeled on Chatwoot, with agentic triage, hybrid RAG and C
> L13: - `/api/chat` and `/api/triage`: Groq first, Gemini fallback, **automatic model detection**, rules-based last resor
> L15: - `platform/`: FastAPI ai-engine (HMAC, injection guard, RRF merge, confidence handoff), Postgres 16 + pgvector wit

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/omnidesk-ai 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `8a8d9d666e8c` · [字段定义](../../DATASET.md)*
