# NanoNets/docext

⭐ 2,090 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/NanoNets/docext) · [官网](https://nanonets.com/document-parsing-and-extraction) · 组织维护

**本地部署的无 OCR 文档信息抽取与基准评测工具包**

docext 是一个本地部署的文档智能工具包，由视觉语言模型驱动，提供三项能力：PDF/图像转 Markdown（含 LaTeX 公式、签名、水印、表格识别与语义标签）；无 OCR 的结构化信息抽取（发票、护照等，含置信度评分）；以及智能文档处理评测平台，覆盖 KIE、VQA、OCR、文档分类、表格抽取、长文档处理与置信度校准七类任务。支持自定义抽取字段、预置模板、多页文档、REST API 接入，运行于 Linux/macOS 自有基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OCR-free 结构化信息抽取，含置信度评分
- PDF/图像转 Markdown，识别公式、签名、水印、表格并打语义标签
- 智能文档处理评测平台（KIE/VQA/OCR/分类/表格等七类任务）
- REST API 与预置模板（发票、护照），支持自定义字段

## 适用场景

- 从发票、护照等文档中批量抽取结构化字段
- 将扫描件或图片文档转换为带语义标记的 Markdown
- 为视觉语言模型的文档处理能力做基准评测

## 场景标签

`模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L31: docext is a comprehensive on-premises document intelligence toolkit powered by vision-language models (VLMs). It pr
> L35: **🔍 Document Information Extraction**: OCR-free extraction of structured information (fields, tables, etc.) from do
> L75: - **On-premises deployment**: Run entirely on your own infrastructure (Linux, MacOS)

## 星数曲线

```mermaid
xychart-beta
    title "NanoNets/docext 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2084 --> 2091
    line [2086, 2085, 2087, 2088, 2089, 2090, 2089, 2090, 2089, 2090, 2089, 2090, 2090]
```

2026-11-27 2,086 → 2026-12-26 2,090（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7e632c1b7935` · [字段定义](../../DATASET.md)*
