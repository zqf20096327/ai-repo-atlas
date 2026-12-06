# liut/morign

⭐ 42 · Go · MIT · 推送 2026-11-15 · [GitHub](https://github.com/liut/morign) · 个人维护 · 中文 README

**Go 版 AI 聊天后端：知识库问答、MCP 工具与 OAuth 认证**

以 Go 编写的聊天服务后端：从 CSV 导入知识库文档，经 Embedding API 生成向量，基于向量检索（可选 LLM 重排）提供问答；支持 SSE 流式聊天 RESTful API、OAuth2 登录、内置 MCP 工具调用、分层记忆衰减机制，以及 WeCom/飞书的多渠道适配。依赖 PostgreSQL 与 Redis，通过 make deps 安装依赖、命令行工具导入数据并初始化数据库，可搭配两个配套前端项目使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CSV 导入知识库并生成向量，检索问答可选 LLM 重排
- 内置 MCP 工具调用与 skills 注入
- OAuth2 登录与 keeper 角色写操作管控
- WeCom/飞书 WebSocket/Webhook 多渠道适配

## 适用场景

- 为团队搭建带知识库问答的聊天机器人后端
- 把问答机器人接入企业微信或飞书渠道
- 通过 RESTful/SSE API 向自有前端提供 AI 聊天服务

## 场景标签

`聊天机器人` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L9: - High-quality Q&A based on vector search, with optional LLM re-rank
> L14: - Built-in MCP (Model Context Protocol) tool support

## 星数曲线

```mermaid
xychart-beta
    title "liut/morign 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-06 42 → 2026-12-06 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `183f1aa4e499` · [字段定义](../../DATASET.md)*
