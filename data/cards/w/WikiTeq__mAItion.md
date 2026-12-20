# WikiTeq/mAItion

⭐ 21 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/WikiTeq/mAItion) · [官网](https://maition.com) · 组织维护

**企业知识聚合 RAG 问答工具：多源连接器+聊天界面**

基于 Docker Compose 编排的一体化 RAG 应用栈，由 rag-of-all-trades 摄取服务、Open WebUI 前端、pgvector 与 Redis 组成。通过连接器从 S3、MediaWiki、Slack、GitHub、Notion 等 19 种内置来源及 100 余种按需来源抽取内容，转换为 Markdown，异步去重入库并支持按源定时调度；聊天侧提供文档/图片就地问答、代码解释器、语音与图像生成、MCP 服务器接入、多用户权限。要求 Docker、OpenRouter 或 OpenAI API key 及 S3 桶，另附 Caddy TLS 反代部署方案。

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

- 19 种内置连接器（S3/MediaWiki/Slack/GitHub/Notion/数据库等）+100 余种按需连接器
- 支持本地与远程 LLM 做嵌入与推理（默认本地 sentence-transformers 嵌入）
- Open WebUI 前端：多模态对话、代码执行、TTS/STT、多用户权限
- MCP 服务器支持及通过 openwebui-mcp 从 Claude Desktop 等 MCP 客户端访问

## 适用场景

- 把分散在多个系统里的公司知识聚到一个聊天入口
- 跨多个知识库集中检索并整理已有资料
- 作为自托管 LLM 的统一入口并做按模型配置与评估

## 场景标签

`RAG` `聊天机器人` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5: mAItion is an all-in-one ready-to-use AI-powered tool that combines your existing knowledge with LLMs,
> L14: * Support for both local and remote LLMs for embedding and inference
> L129: - **Filter function** (`functions/function.py`) — intercepts every user message and injects ROAT context automatic

## 星数曲线

```mermaid
xychart-beta
    title "WikiTeq/mAItion 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-05", "2026-12-20"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-21 20 → 2026-12-20 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7e600ff91c54` · [字段定义](../../DATASET.md)*
