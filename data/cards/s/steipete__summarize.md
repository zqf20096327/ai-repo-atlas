# steipete/summarize

⭐ 6,924 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/steipete/summarize) · [官网](https://summarize.sh) · 个人维护

**对 URL/视频/播客/文件生成摘要的 CLI 与浏览器扩展**

从网页、PDF/图片/文本文件、YouTube、播客及其他音视频提取干净文本并产出摘要。提供 Node.js CLI、Chrome 侧边栏与 Firefox 侧边栏扩展三种使用形态。本地抽取无需 API key；生成摘要需配置模型提供方或已认证的编码 CLI。支持 14 种界面语言、视频幻灯片帧与 OCR、本地或云端转录，提供 @steipete/summarize-core 程序库供编程调用。npm 包要求 Node.js 24 以上。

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

- 网页/PDF/YouTube/播客/音视频多类输入的文本抽取与摘要
- --extract 本地抽取路径无需 API key
- 支持配置 API 提供方、OpenAI 兼容端点、Ollama、OpenRouter 及已认证编码 CLI 作为后端
- 视频幻灯片帧抽取、可选 OCR 与时间戳输出

## 适用场景

- 快速获取网页文章或长视频的要点摘要
- 为播客和音视频生成或回退到转录文本
- 通过 --json 输出接入自动化流程

## 场景标签

`文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: Summarize extracts clean text and produces summaries from web pages, files, YouTube videos, podcasts, and other audi
> L112: Model IDs use `provider/model` names. Summarize works with configured API providers, OpenAI-compatible endpoints, 

## 星数曲线

```mermaid
xychart-beta
    title "steipete/summarize 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 6880 --> 6929
    line [6884, 6885, 6889, 6895, 6896, 6898, 6903, 6906, 6907, 6910, 6909, 6910, 6912, 6915, 6916, 6923, 6925, 6924, 6924]
```

2026-11-29 6,884 → 2026-12-28 6,924（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a201df06c9f9` · [字段定义](../../DATASET.md)*
