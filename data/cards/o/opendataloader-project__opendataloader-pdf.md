# opendataloader-project/opendataloader-pdf

⭐ 30,459 · Java · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/opendataloader-project/opendataloader-pdf) · [官网](https://opendataloader.org) · 组织维护

**面向 AI 数据准备的 PDF 解析器：输出 Markdown/JSON/HTML**

开源 PDF 解析工具，从 PDF 提取带正确阅读顺序的 Markdown、带边界框的 JSON 及 HTML。默认本地确定性模式基于 Java 运行；hybrid 模式将复杂页面（复杂表格、扫描件、公式、图表）路由到 AI 后端处理，含 80+ 语言 OCR、LaTeX 公式提取与图表描述生成。提供 Python/Node.js/Java 三种 SDK 与 LangChain 集成，README 给出面向 RAG 的 3 行代码用法。限制：不处理 Word/Excel/PPT；每次 convert() 会启动 JVM 进程，重复调用较慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 51,28 位贡献者
- 涨星:近 1 天 **+7**(自 20261016 起算)
- 安装:pypi 包 `opendataloader-pdf` 月下载 144,214

## 能力要点

- 提取 Markdown、带边界框的 JSON 与 HTML 三种输出
- hybrid 模式：简单页面本地处理，复杂页面路由到 AI 后端
- 内置 80+ 语言 OCR（EasyOCR 默认，可切换 RapidOCR/Tesseract/ocrmac 等）
- 提供 Python、Node.js、Java SDK 及 LangChain 集成

## 适用场景

- 为 RAG 管道把 PDF 转成可分块的结构化 Markdown
- 需要引用出处时用带边界框的 JSON 做来源定位
- 批量处理扫描件 PDF 并提取多语言文本
- 从科学论文 PDF 中提取 LaTeX 公式与图表描述

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 🔍 **PDF parser for AI data extraction** — Extract Markdown, JSON (with bounding boxes), and HTML from any PDF. #1 i
> L22: **Requires**: Java 11+ and Python 3.11+ (Node.js | Java also available)
> L45: |**PDF structure lost during parsing** — wrong reading order, broken tables, no element coordinates|Deterministic l

## 星数曲线

```mermaid
xychart-beta
    title "opendataloader-project/opendataloader-pdf 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 30301 --> 30473
    line [30315, 30329, 30340, 30347, 30352, 30355, 30357, 30361, 30369, 30373, 30378, 30380, 30381, 30383, 30384, 30382, 30386, 30404, 30442, 30443, 30446, 30451, 30453, 30459]
```

2026-11-17 30,315 → 2026-12-16 30,459（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9e13ff91615c` · [字段定义](../../DATASET.md)*
