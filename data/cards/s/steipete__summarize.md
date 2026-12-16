# steipete/summarize

⭐ 6,907 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/steipete/summarize) · [官网](https://summarize.sh) · 个人维护

**面向开发者的链接/音视频内容摘要 CLI 与浏览器扩展**

从网页、PDF/图片/文本文件、YouTube、播客及音视频中提取干净文本并生成摘要，提供 Node.js CLI、npm 核心库与 Chrome 侧边栏/Firefox 侧边栏扩展。无 API key 时可做纯内容提取（Readability，含 Markdown 与 Firecrawl 回退）；模型摘要需配置 provider 或认证编码 CLI。媒体处理优先使用已有字幕/转录，回退到本地或云端转录；原生 ffmpeg/yt-dlp/tesseract 为可选扩展，并内置 WebAssembly FFmpeg 路径。要求 Node.js 24+。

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

- 多源输入：网页、PDF/图片/文本、YouTube、播客、音视频与视频幻灯片
- 无 API key 即可 --extract 纯提取；模型摘要支持 provider/model 配置与 auto 选择
- 扩展直连模式无需伴生服务；可选 daemon 接入 CLI 模型后端、OCR 与共享缓存
- 14 种界面语言本地化，摘要语言独立设置

## 适用场景

- 给网页/长文生成要点摘要供阅读或归档
- 把 YouTube 视频和播客转成文字稿与摘要
- 在浏览器侧边栏直接总结当前标签页并与内容对话
- 通过 --json 输出把提取/摘要集成进自动化流程

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: Summarize extracts clean text and produces summaries from web pages, files, YouTube videos, podcasts, and other audi
> L46: For a model-generated summary, configure a supported provider or use an authenticated coding CLI:
> L104: Model IDs use `provider/model` names. Summarize works with configured API providers, OpenAI-compatible endpoints, 

## 星数曲线

```mermaid
xychart-beta
    title "steipete/summarize 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 6838 --> 6913
    line [6844, 6860, 6866, 6867, 6870, 6874, 6875, 6874, 6877, 6881, 6884, 6885, 6889, 6895, 6896, 6898, 6903, 6906, 6907, 6907]
```

2026-11-17 6,844 → 2026-12-16 6,907（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `1daa27f0a617` · [字段定义](../../DATASET.md)*
