# jammaru/sakutto

⭐ 327 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jammaru/sakutto) · [官网](https://chrome.google.com/webstore/detail/mhlbjjijfkoghmcjndgdimhdlfkhadfl) · 个人维护

**浏览器本地翻译扩展：网页/PDF/字幕即装即译**

面向 Chrome 与 Firefox 用户的浏览器扩展，在设备本地用 PLaMo 3 Translate 模型（经 wllama/WebGPU 或 CPU）翻译网页、选中文本、PDF（含扫描件）、图片、视频字幕与正在输入的文本，支持 53 种语言双向翻译与やさしい日本語目标。默认引擎全部本地运行、无需账号、无遥测；Chrome 上 11 个额外目标语言由浏览器内置翻译器处理。模型权重从 Hugging Face 下载（默认约 546 MB），另有实验性的本地 OpenAI 兼容服务器后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 PLaMo 3 Translate，53 种语言双向翻译，离线可用
- 版面保持的 PDF 翻译，扫描页用本地 PP-OCRv6 识别
- 视频字幕（YouTube/X/直播）实时覆盖翻译
- 全局与按站点术语表（每表 5,000 条，CSV 导入导出）

## 适用场景

- 阅读外文网页和英文论文 PDF，无需上传到任何服务器
- 看 YouTube 视频时实时翻译字幕
- 在 Gmail/Outlook 里翻译正在撰写的邮件
- 用术语表固定产品名和技术词汇的译法

## 场景标签

 · 领域:浏览器工具/机器翻译

## 证据(README 行号)

> L16: Sakutto is an unofficial Chrome and Firefox extension that translates web pages, PDFs (including scans), images, vi
> L121: No, not by default. Translation runs on your device, and the developer receives no page text, selections, glossary
> L125: PLaMo 3 Translate supports **53 languages in either direction**, and the source language is detected from the page

## 星数曲线

```mermaid
xychart-beta
    title "jammaru/sakutto 星数(近 24 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 178 --> 340
    line [191, 218, 234, 238, 240, 252, 258, 264, 272, 275, 274, 279, 282, 284, 304, 307, 309, 312, 313, 316, 320, 325, 327, 327]
```

2026-11-10 191 → 2026-12-07 327（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fabc76558014` · [字段定义](../../DATASET.md)*
