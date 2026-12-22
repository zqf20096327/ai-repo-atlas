# steipete/summarize

⭐ 6,915 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/steipete/summarize) · [官网](https://summarize.sh) · 个人维护

**对 URL/YouTube/播客/文件生成摘要的 CLI 与浏览器扩展**

Summarize 从网页、PDF/图片/文本文件、YouTube 视频、播客及其他音视频内容中提取纯文本并生成摘要，提供 Node.js CLI、Chrome 侧边栏扩展和 Firefox 侧边栏。本地 --extract 无需 API key；生成摘要需配置模型提供方或复用已有编码 CLI，默认 auto 模式在已配置的提供方间选择。界面支持 14 种语言，摘要语言可独立指定；优先使用已有字幕/转写，原生 ffmpeg/yt-dlp/tesseract 扩展媒体与 OCR 能力。需 Node.js 24+（npm 包），Homebrew 与 GitHub Releases 提供独立构建。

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

- 支持网页、PDF/图片、YouTube、播客与音视频多类输入的提取与摘要
- 本地 --extract 模式无需 API key，结果输出到 stdout
- 提供 CLI、Chrome/Firefox 扩展与 @steipete/summarize-core 库三种使用形态
- 14 种界面语言，摘要语言可独立设置

## 适用场景

- 把网页或视频内容快速转成摘要要点
- 为长播客/视频生成带时间戳的转写与幻灯片帧
- 通过 --json 输出把摘要集成到自动化流程

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: Summarize extracts clean text and produces summaries from web pages, files, YouTube videos, podcasts, and other audi
> L99: Model IDs use `provider/model` names. Summarize works with configured API providers, OpenAI-compatible endpoints, O

## 星数曲线

```mermaid
xychart-beta
    title "steipete/summarize 星数(近 18 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 6870 --> 6919
    line [6875, 6874, 6877, 6881, 6884, 6885, 6889, 6895, 6896, 6898, 6903, 6906, 6907, 6910, 6909, 6910, 6912, 6915]
```

2026-11-23 6,875 → 2026-12-22 6,915（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ef228edb84f8` · [字段定义](../../DATASET.md)*
