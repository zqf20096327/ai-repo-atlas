# Kav-K/GPTDiscord

⭐ 1,848 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Kav-K/GPTDiscord) · 个人维护

**把 OpenAI 聊天/图像/转录/搜索接入 Discord 的机器人**

以 Python（3.11–3.13）或 Docker Compose 运行的 Discord 机器人，通过斜杠命令提供 Chat Completions 对话（含视觉与推理模型）、图像生成、语音转录、内容审核与原生联网搜索。可选集成文档索引问答（含 GitHub/YouTube 读取器）、Qdrant/Pinecone 记忆后端、E2B 代码执行与 Replicate 视觉回退，各集成独立安装 extra。需 OpenAI 与 Discord token 配置，支持按角色 ID 限制访问；媒体转录依赖 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /gpt ask 与 /gpt converse 支持视觉与推理模型，默认模型与限制集中管理
- /web 使用 Responses API 原生 web search 并展示来源链接
- 文档索引支持 GitHub/YouTube/Google Docs/PDF/音视频转录等多源读取
- Qdrant/Pinecone 记忆后端与 E2B 代码执行为独立可选集成

## 适用场景

- 在 Discord 服务器里直接进行 ChatGPT 式对话与图像生成
- 为频道建立文档索引做知识库问答与索引聊天
- 用 /web 检索近期信息并保留可点击来源
- 给 YouTube 视频生成转录与摘要内容

## 场景标签

`聊天机器人` `图像生成` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: OpenAI chat, vision, image generation, transcription, moderation, and web search in Discord. Python **3.11–3.13** is
> L11: - `/gpt ask` and `/gpt converse` use current Chat Completions models, including vision and reasoning models. Defaul
> L82: |Document Q&A / indexes|`pip install '.[index]'`|`ENABLE_INDEXING=true` and OpenAI access|

## 星数曲线

```mermaid
xychart-beta
    title "Kav-K/GPTDiscord 星数(近 8 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-12-03", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1847 --> 1854
    line [1852, 1853, 1852, 1851, 1850, 1849, 1848, 1848]
```

2026-11-17 1,852 → 2026-12-16 1,848（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5e4b87428d2f` · [字段定义](../../DATASET.md)*
