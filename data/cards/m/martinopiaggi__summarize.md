# martinopiaggi/summarize

⭐ 239 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/martinopiaggi/summarize) · [官网](https://summarize.martino.im) · 个人维护

**从 11+ 来源生成视频 AI 摘要的多接口工具**

将 YouTube、TikTok、Instagram、本地文件等 11+ 来源的视频转为结构化 Markdown 摘要（问答、事实核查、教程、Mermaid 图、文章等）。基于转录缓存，配合任何 OpenAI 兼容 LLM 与用户自带 API key 运行；提供 CLI、Streamlit、HTTP API、Telegram bot、Docker、Raycast 与 agent skill 多种接口，输出可打印为带时间戳的 A4 PDF。需要 Python 3.10+、PATH 中的 ffmpeg 及 API key。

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

- 11+ 来源的转录与摘要，含本地文件
- 任意 OpenAI 兼容 LLM，自带 API key（含 Groq 免费额度）
- CLI / Streamlit / HTTP API / Telegram bot / Docker / Raycast / agent skill 多接口
- 带可点击时间戳的排版 PDF 输出，无需 LaTeX

## 适用场景

- 把讲座或长视频转成结构化 Markdown 笔记
- 通过 Telegram bot 发链接即收视频摘要
- 批量总结 TikTok/Instagram 等平台视频内容

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: > Turn any video — a lecture, TikTok, or Drive recording — into distilled markdown: Q&A, fact-checks, tutorials, Mer
> L7: - **11+ sources**: Local-first summarization for YouTube, Instagram, TikTok, X, Reddit, Facebook, Drive, Dropbox, lo
> L8: - **Bring your own API keys**: Works with any OpenAI-compatible LLM, Perplexity models, LiteLLM

## 星数曲线

```mermaid
xychart-beta
    title "martinopiaggi/summarize 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-05"]
    y-axis "stars" 229 --> 240
    line [233, 230, 233, 234, 235, 236, 237, 238, 239, 238, 239, 239]
```

2026-11-02 233 → 2026-12-05 239（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d15e0946f5d7` · [字段定义](../../DATASET.md)*
