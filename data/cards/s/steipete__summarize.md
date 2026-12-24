# steipete/summarize

⭐ 6,923 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/steipete/summarize) · [官网](https://summarize.sh) · 个人维护

**面向开发者的 URL/视频/音频/文件内容摘要 CLI 与浏览器扩展**

从网页、PDF、图片、YouTube、播客及音视频文件提取干净文本并生成摘要，提供 Node.js CLI、npm 库（@steipete/summarize-core）及 Chrome 侧边栏/Firefox 侧栏扩展。摘要由配置的模型提供方生成，默认 auto 模式在已配置 provider 间自动选择，也可调用已登录的编码 CLI。无需 API key 时仍可运行 --extract 做纯文本提取。界面支持 14 种语言；媒体转写优先使用已有字幕，可选安装 ffmpeg/yt-dlp/tesseract 扩展编解码、幻灯片与 OCR 能力，另内置 WebAssembly FFmpeg 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持网页/PDF/图片/YouTube/播客/音视频的文本提取与摘要
- 无需 API key 的本地 --extract 提取路径
- 模型 ID 使用 provider/model 命名，支持 OpenAI 兼容端点与 Ollama 等
- Chrome/Firefox 扩展可摘要当前标签页、与内容对话并处理视频转写与幻灯片

## 适用场景

- 把长网页或 YouTube 视频压缩成短摘要
- 给播客音频生成带说话人标签的转写文本
- 通过 --json 输出把摘要嵌入自动化流水线
- 在浏览器侧边栏中边看网页边提问与摘要

## 场景标签

`语音识别` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L8: Summarize extracts clean text and produces summaries from web pages, files, YouTube videos, podcasts, and other audi
> L112: Model IDs use `provider/model` names. Summarize works with configured API providers, OpenAI-compatible endpoints, 
> L81: |Audio and video|Local or cloud transcription, with optional speaker labels|

## 星数曲线

```mermaid
xychart-beta
    title "steipete/summarize 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6870 --> 6927
    line [6874, 6877, 6881, 6884, 6885, 6889, 6895, 6896, 6898, 6903, 6906, 6907, 6910, 6909, 6910, 6912, 6915, 6916, 6923]
```

2026-11-25 6,874 → 2026-12-24 6,923（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a0cc2b2c3461` · [字段定义](../../DATASET.md)*
