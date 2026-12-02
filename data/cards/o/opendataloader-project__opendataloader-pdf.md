# opendataloader-project/opendataloader-pdf

⭐ 30,380 · Java · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/opendataloader-project/opendataloader-pdf) · [官网](https://opendataloader.org) · 组织维护

**将 PDF 解析为 AI 可用的 Markdown/JSON/HTML 并自动加标签的解析器**

面向 AI 数据管线与无障碍自动化的 PDF 解析器：从 PDF 提取 Markdown、带边界框的 JSON 和 HTML，提供确定性本地模式与混合模式（复杂页路由到 AI 后端，含 80+ 语言 OCR、表格、LaTeX 公式、图表描述）。另一条功能线是把未加标签的 PDF 自动转为可供屏幕阅读器使用的 Tagged PDF（Apache 2.0），PDF/UA-1/2 导出为付费附加项。通过 Python/Node.js/Java SDK 提供安装，运行需 Java 11+，混合模式后端首次启动需下载模型。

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

- 输出 Markdown、带 bounding box 的 JSON 与 HTML 三种格式
- 混合模式：简单页本地处理，复杂页路由至 AI 后端
- 内置 OCR 支持 EasyOCR/RapidOCR/Tesseract/ocrmac 等多引擎（80+ 语言）
- 自动为未加标签 PDF 生成 Tagged PDF（基于 Well-Tagged PDF 规范）

## 适用场景

- 为 RAG 系统把 PDF 批量转成可分块的结构化 Markdown
- 对扫描件做 OCR 并保留元素坐标以便溯源引用
- 批量将未加标签的 PDF 转为无障碍 Tagged PDF

## 场景标签

`文档解析` `RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 🔍 **PDF parser for AI data extraction** — Extract Markdown, JSON (with bounding boxes), and HTML from any PDF. #1 i
> L52: |**PDF structure lost during parsing** — wrong reading order, broken tables, no element coordinates|Deterministic l

## 星数曲线

```mermaid
xychart-beta
    title "opendataloader-project/opendataloader-pdf 星数(近 25 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 29943 --> 30419
    line [30118, 30124, 30131, 30134, 29982, 30239, 30273, 30277, 30283, 30296, 30299, 30304, 30315, 30329, 30340, 30347, 30352, 30355, 30357, 30361, 30369, 30373, 30378, 30380, 30380]
```

2026-10-30 30,118 → 2026-12-02 30,380（+262）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `7736c1f78e65` · [字段定义](../../DATASET.md)*
