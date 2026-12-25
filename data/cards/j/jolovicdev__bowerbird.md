# jolovicdev/bowerbird

⭐ 24 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jolovicdev/bowerbird) · 个人维护

**本地优先的开源 NotebookLM 替代品：引用逐条核验的研究笔记**

以 Rust 编写的研究笔记应用：将 PDF、Word、EPUB、网页、YouTube 字幕与音视频录入笔记本，检索采用 SQLite FTS5 关键词与 EmbeddingGemma 向量加权融合，模型回答带引用且每条引文会被回查原文，未命中的标记为 unverified。支持笔记、报告、闪卡、思维导图、PPTX 等学习材料生成，OCR（PP-OCRv5）与语音转写（Whisper）、配音（Kokoro）均在本地运行。笔记本为磁盘上的普通文件夹，提供桌面端（Linux/macOS/Windows）、Android 与 Docker/Web 部署，模型可通过任意兼容 provider 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条引文回查原文并统计验证数，可点击引用跳转到高亮段落
- 本地 OCR、Whisper 转写与 Kokoto 语音，笔记本为纯文本文件夹
- 关键词（BM25）与向量（EmbeddingGemma）融合检索，无需模型调用也可搜索
- 支持 Anki 导出、BibTeX 导出与 Markdown 带脚注的对话导出

## 适用场景

- 向自己的 PDF 与录像提问，并获得可核验出处的回答
- 家庭服务器或 NAS 上自建私有文档问答服务
- 从文献生成学习材料：闪卡、测验、时间线与思维导图

## 场景标签

`文档问答` `科研工具` `OCR` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L6: Add PDFs, books, web pages, YouTube videos and recordings, then ask
> L62: - **Search by keyword and by meaning:** passages are found with SQLite FTS5
> L81: - **Runs where you work:** a web app served from your machine, a desktop app

## 星数曲线

```mermaid
xychart-beta
    title "jolovicdev/bowerbird 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 25
    line [16, 17, 18, 20, 22, 23, 24, 24]
```

2026-11-26 16 → 2026-12-25 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `12410d456a2e` · [字段定义](../../DATASET.md)*
