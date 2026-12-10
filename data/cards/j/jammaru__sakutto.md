# jammaru/sakutto

⭐ 330 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/jammaru/sakutto) · [官网](https://chrome.google.com/webstore/detail/mhlbjjijfkoghmcjndgdimhdlfkhadfl) · 个人维护 · 中文 README

**本地 LLM 驱动的浏览器翻译扩展：页面/PDF/字幕全离线翻译**

面向普通用户的 Chrome/Firefox 扩展，使用 PLaMo 3 Translate（经 wllama/WebGPU 或 CPU）在本机翻译网页、选中文本、PDF（含扫描件 PP-OCRv6 OCR）、图片、YouTube/X 视频字幕及正在输入的文本。默认模型约 546 MB 从 Hugging Face 下载后离线运行，无账号、无遥测。支持布局保持式 PDF 翻译、全局/站点级术语表（CSV 导入导出）、やさしい日本語目标，以及实验性接入本地 OpenAI 兼容服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PLaMo 3 Translate 本机翻译 53 种语言，默认 0.8B Q4_K_M 模型约 546 MB 离线运行
- 布局感知 PDF 翻译：双栏/表格/旋转页保留结构，扫描页用 PP-OCRv6 本机 OCR
- 全局与站点级术语表（每表 5,000 条）与やさしい日本語目标
- 实验性接入本地 OpenAI 兼容服务器（LM Studio/Ollama/llama-server 等，仅 PLaMo 模型）

## 适用场景

- 离线阅读外文网页并整页翻译
- 翻译英文论文或日文扫描 PDF 并保留排版
- 看 YouTube/X 视频时实时翻译字幕
- 写邮件/GM外消息时用 Alt+T 翻译草稿

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L16: Sakutto is an unofficial Chrome and Firefox extension that translates web pages, PDFs (including scans), images, vi
> L24: - **Local-first by default.** Page text, selections, your glossary, and translations stay on your device. There is 

## 星数曲线

```mermaid
xychart-beta
    title "jammaru/sakutto 星数(近 24 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 207 --> 341
    line [218, 234, 238, 240, 252, 258, 264, 272, 275, 274, 279, 282, 284, 304, 307, 309, 312, 313, 316, 320, 325, 327, 328, 330]
```

2026-11-11 218 → 2026-12-10 330（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `ccd104e3d568` · [字段定义](../../DATASET.md)*
