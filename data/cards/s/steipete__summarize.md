# steipete/summarize

⭐ 6,916 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/steipete/summarize) · [官网](https://summarize.sh) · 个人维护

**面向终端用户从网页/视频/音频提取摘要的 CLI 与浏览器扩展**

以 Node.js CLI 和 Chrome/Firefox 浏览器扩展两种形态运行，从网页、PDF、图片、YouTube、播客及其他音视频内容提取纯文本并生成摘要。提供 --extract 纯提取模式（无需 API key）、--json 自动化输出、视频幻灯片帧与 OCR；媒体处理优先使用已有字幕，缺失时走本地或云端转写，可选用 ffmpeg/yt-dlp/tesseract 扩展格式支持。摘要由配置的模型提供方或已认证的编码 CLI 生成，默认 auto 模型在多个已配置提供方之间选择。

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

- 支持网页、PDF/图片、YouTube、播客与音视频的提取与摘要
- --extract 模式无需 API key 即可本地提取文本
- 扩展提供 Side Panel 摘要、内容对话与转写/幻灯片处理
- 接口本地化覆盖 14 种语言，摘要语言可独立指定

## 适用场景

- 快速获取网页或长文的核心内容
- 为 YouTube 视频和播客提取转写与摘要
- 通过 --json 输出接入自动化流程
- 在浏览器侧栏对当前标签页提问和总结

## 场景标签

`语音识别` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: Summarize extracts clean text and produces summaries from web pages, files, YouTube videos, podcasts, and other audi
> L99: Model IDs use `provider/model` names. Summarize works with configured API providers, OpenAI-compatible endpoints, O

## 星数曲线

```mermaid
xychart-beta
    title "steipete/summarize 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6870 --> 6920
    line [6875, 6874, 6877, 6881, 6884, 6885, 6889, 6895, 6896, 6898, 6903, 6906, 6907, 6910, 6909, 6910, 6912, 6915, 6916]
```

2026-11-24 6,875 → 2026-12-23 6,916（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6d5be12cbc15` · [字段定义](../../DATASET.md)*
