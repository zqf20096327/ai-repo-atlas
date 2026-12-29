# martinopiaggi/summarize

⭐ 243 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/martinopiaggi/summarize) · [官网](https://summarize.martino.im) · 个人维护

**从多来源视频生成 markdown 摘要的命令行工具**

将 YouTube、TikTok、Instagram、本地文件等 11+ 来源的视频转录并生成 markdown 摘要（问答、事实核查、教程、Mermaid 图等），提供 CLI、Streamlit、HTTP API、Telegram bot、Docker 与 Raycast 等多种使用方式。用户自带 OpenAI 兼容 API key，支持缓存转录以恢复未完成摘要或更换风格；无对白视频可用 openai-vision 预设上传视觉内容。需要 Python 3.10+ 与 ffmpeg。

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

- 11+ 视频来源的本地优先摘要
- CLI · Streamlit · HTTP API · Telegram bot · Docker · Raycast 多种接口
- 缓存转录可恢复部分摘要或换风格重排
- 所有界面可打印带可点击时间戳的 A4 PDF

## 适用场景

- 把讲座或长视频转成结构化 markdown 笔记
- 为无对白视频调用视觉模型生成摘要
- 用 Telegram bot 远程提交视频做摘要

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L5: > Turn any video — a lecture, TikTok, or Drive recording — into distilled markdown: Q&A, fact-checks, tutorials, Mer
> L8: - **Bring your own API keys**: Works with any OpenAI-compatible LLM, Perplexity models, LiteLLM

## 星数曲线

```mermaid
xychart-beta
    title "martinopiaggi/summarize 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-29"]
    y-axis "stars" 237 --> 244
    line [238, 239, 241, 242, 243, 243]
```

2026-11-30 238 → 2026-12-29 243（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6daccf90cd65` · [字段定义](../../DATASET.md)*
