# ngoducthangqt-maker/Morign

⭐ 54 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ngoducthangqt-maker/Morign) · 个人维护 · 中文 README

**给团队搭建带知识库问答与 MCP 工具的聊天后端**

用 Go 编写的 AI 聊天后端服务：从 CSV 导入语料，经 Embedding API 生成向量，基于向量相似度检索回答（相似度阈值与匹配数可配置，可选 LLM 重排）；内置 MCP 工具调用、分层记忆衰减机制、SSE 流式接口与 OAuth2 登录，并提供 keeper 角色管控写操作与管理端点。支持企业微信与飞书的 WebSocket/Webhook 渠道接入，依赖 PostgreSQL 与 Redis 存储，通过 YAML 预设欢迎语、系统提示词与渠道配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CSV 语料导入 + Embedding 向量化 + 向量检索问答，可选 LLM 重排
- 内置 MCP 工具调用，agent 工具循环与超时均可配置
- OAuth2 登录与 keeper 角色权限管控
- 企业微信/飞书多渠道适配与分层记忆机制

## 适用场景

- 自建企业知识库问答机器人并接入飞书或企业微信
- 部署带流式输出的内部 AI 聊天服务
- 用自有语料生成问答对并构建向量检索库

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: AI chat backend with knowledge base Q&A, MCP tools, and OAuth authentication
> L11: - High-quality Q&A based on vector search, with optional LLM re-rank
> L16: - Built-in MCP (Model Context Protocol) tool support

## 星数曲线

```mermaid
xychart-beta
    title "ngoducthangqt-maker/Morign 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7 --> 58
    line [11, 49, 52, 54]
```

2026-12-17 11 → 2026-12-24 54（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `36a72c4b0140` · [字段定义](../../DATASET.md)*
