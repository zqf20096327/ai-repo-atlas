# Kav-K/GPTDiscord

⭐ 1,848 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Kav-K/GPTDiscord) · 个人维护

**Discord 服务器的一体化 GPT 机器人：对话、画图、转写、审核、检索**

以 Discord bot 形式封装 OpenAI API 的多命令界面：/gpt ask 与 /gpt converse 提供 Chat Completions 对话（含视觉与推理模型），/dalle draw 调用当前 GPT Image API 生成图片并作为附件发送，另含语音转写、内容审核与 /web 网络搜索（Parallel 源摘录或 OpenAI 合成答案，可自动选择）。文档索引、Qdrant/Pinecone 记忆、E2B 代码执行、Replicate、DeepL 等为可选集成，需单独安装 extras 与配置密钥。需 Python 3.11–3.13，支持源码运行与 pypi 安装（gpt3discord 命令），FFmpeg 用于媒体转写。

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

- /gpt 对话（视觉与推理模型）、/dalle draw 图像生成、转写、审核、/web 搜索命令集
- 可选集成：文档索引、Qdrant/Pinecone 记忆、E2B 代码执行、Replicate 兜底视觉、DeepL 翻译
- OPENAI_BASE_URL 支持兼容端点；BOT_ACCESS_ROLE_IDS 角色限制与 USER_INPUT_API_KEYS 每用户密钥
- 对话恢复机制：REST 轮询 + sqlite 游标，最多四个并发会话

## 适用场景

- 在 Discord 服务器里直接与 GPT 对话并生成图片
- 为频道建立文档索引做问答/自定义知识库
- 多成员共用 bot 时用角色限制与每用户密钥控制 API 花费

## 场景标签

`聊天机器人` `图像生成` `语音识别` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: OpenAI chat, vision, image generation, transcription, moderation, and web search in Discord. Python **3.11–3.13** is
> L11: - `/gpt ask` and `/gpt converse` use current Chat Completions models, including vision and reasoning models. Defaul
> L103: |Document Q&A / indexes|`pip install '.[index]'`|`ENABLE_INDEXING=true` and OpenAI access|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `52b9f4915c85` · [字段定义](../../DATASET.md)*
