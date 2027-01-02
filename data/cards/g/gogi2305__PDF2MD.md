# gogi2305/PDF2MD

⭐ 13 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/gogi2305/PDF2MD) · 个人维护 · 中文 README

**批量把 PDF/扫描件/压缩包转 Markdown 并检测 OCR 丢文的桌面工具**

Tkinter 桌面应用（Windows/Linux/macOS），将 PDF、扫描件、照片、Office 文件及 ZIP/RAR/7z 压缩包批量转为 Markdown；OCR 可走 LlamaParse/Gemini/Mistral/GLM 云服务，也可用 RapidOCR/Windows OCR 本地离线识别。生成质量报告，标注疑似丢页、乱码与双引擎分歧。Search 标签页用 Gemini embedding 建本地向量索引，以检索片段回答问题并列出来源；回答可由 Gemini 或 Ollama 生成，但索引构建需将文本发送至 Gemini。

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

- 批量转换混合来源（文件夹/嵌套压缩包/多页 TIFF/Office），带去重与断点续转
- 质量报告：丢页检测、乱码标记、第二 OCR 引擎交叉比对 diff
- 本地离线识别路径：RapidOCR（PP-OCRv5）或 Windows 内置 OCR，无需 API key
- RAG 问答仅基于检索片段并附来源引用，OCR 结果有缓存

## 适用场景

- 把整柜扫描件和归档批量转成 Markdown 并找出可能丢文的页
- 在本地离线识别涉密扫描件（仅识别环节不上传）
- 对已转换文档做带出处的问答检索

## 场景标签

`OCR` `文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Desktop app (Tkinter, Windows / Linux / macOS) that turns PDFs, scans, photos and
> L28:  - Scanned PDFs, TIFF scans and photos (JPG/PNG/WEBP) — via OCR: LlamaParse, Google Gemini, Mistral OCR or GLM-OCR,
> L148: - Answered by Gemini (cloud) or Ollama (local)

## 星数曲线

```mermaid
xychart-beta
    title "gogi2305/PDF2MD 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3432d1aea095` · [字段定义](../../DATASET.md)*
