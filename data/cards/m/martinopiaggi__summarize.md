# martinopiaggi/summarize

⭐ 243 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/martinopiaggi/summarize) · [官网](https://summarize.martino.im) · 个人维护

**面向个人用户：把多来源视频转成结构化 markdown 摘要**

读取 YouTube、X、Instagram、TikTok、Reddit、Facebook、Drive、Dropbox 与本地文件等来源的视频，生成含问答、事实核查、教程、Mermaid 图、文章等形态的 markdown 摘要。通过 yt-dlp 转录并支持字幕缓存；无对白视频可用 openai-vision 预设将视频上传至 OpenAI。支持 CLI、Streamlit、HTTP API、Telegram bot、Raycast、Agent skill 多种界面，可打印为带时间戳的 PDF。需 Python 3.10+、ffmpeg 及 OpenAI 兼容 API key。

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

- 支持 11+ 种视频来源的本地转录与摘要
- 兼容任意 OpenAI-compatible LLM，含 Groq/LiteLLM 通道
- CLI/Streamlit/HTTP API/Telegram bot/Docker/Raycast 多界面
- 可从各界面打印带可点击时间戳的 A4 PDF

## 适用场景

- 把课程讲座视频转成 markdown 笔记与问答
- 批量摘要 TikTok/Instagram 等短视频内容
- 为无对白视频启用视觉模式生成摘要

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: > Turn any video — a lecture, TikTok, or Drive recording — into distilled markdown: Q&A, fact-checks, tutorials, Mer
> L8: - **Bring your own API keys**: Works with any OpenAI-compatible LLM, Perplexity models, LiteLLM
> L26: Requires Python 3.10+, **ffmpeg** on `PATH`, and an OpenAI-compatible API key in `.env`.

## 星数曲线

```mermaid
xychart-beta
    title "martinopiaggi/summarize 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 237 --> 244
    line [239, 238, 239, 241, 242, 243, 243]
```

2026-11-27 239 → 2026-12-26 243（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5ccd7daa744f` · [字段定义](../../DATASET.md)*
