# martinopiaggi/summarize

⭐ 243 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/martinopiaggi/summarize) · [官网](https://summarize.martino.im) · 个人维护

**将多平台视频转为 markdown 摘要的命令行与自托管工具**

读取 YouTube、Instagram、TikTok、X、Reddit、Facebook、Drive、Dropbox 及本地文件中的视频，生成含问答、事实核查、教程、Mermaid 图、文章等形式的 markdown 摘要。提供 CLI、Streamlit 网页、HTTP API、Telegram bot、Raycast 插件与 Agent skill 多种入口，支持转录缓存、yt-dlp 回退与视觉模式等可选组件。运行需 Python 3.10+、ffmpeg 及 OpenAI 兼容 API key，可通过 pipx 安装或 Docker 部署。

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

- 支持 11+ 种视频来源的本地化摘要处理
- 兼容任意 OpenAI-compatible LLM、Perplexity 与 LiteLLM
- CLI、Streamlit、HTTP API、Telegram bot、Docker、Raycast、Agent skill 多种接口
- 输出可打印 PDF 的排版文档，含可点击时间戳

## 适用场景

- 把讲座或长视频整理成带时间戳的 markdown 笔记
- 通过 Telegram 发送链接直接获取摘要
- 为视频内容生成事实核查或教程式摘要

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: > Turn any video — a lecture, TikTok, or Drive recording — into distilled markdown: Q&A, fact-checks, tutorials, Mer
> L7: - **11+ sources**: Local-first summarization for YouTube, Instagram, TikTok, X, Reddit, Facebook, Drive, Dropbox, lo
> L8: - **Bring your own API keys**: Works with any OpenAI-compatible LLM, Perplexity models, LiteLLM

## 星数曲线

```mermaid
xychart-beta
    title "martinopiaggi/summarize 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-03", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 237 --> 244
    line [239, 238, 239, 241, 242, 243, 243]
```

2026-11-25 239 → 2026-12-24 243（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `523f475cddd7` · [字段定义](../../DATASET.md)*
