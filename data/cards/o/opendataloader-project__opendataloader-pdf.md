# opendataloader-project/opendataloader-pdf

⭐ 30,821 · Java · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/opendataloader-project/opendataloader-pdf) · [官网](https://opendataloader.org/dataloader) · 组织维护

**面向 AI 数据准备的 PDF 解析库：输出 Markdown/JSON/HTML**

提供 Python/Node.js/Java SDK 的 PDF 解析工具，从 PDF 提取带 bounding box 的 Markdown、JSON 与 HTML。默认本地确定性模式处理常规版面（XY-Cut++ 阅读顺序、表格、标题层级）；hybrid 模式将复杂页面路由到本地 AI 后端，支持 OCR（EasyOCR 等多引擎）、LaTeX 公式提取与图表 AI 描述。运行需 Java 11+，README 自述基准得分并附多引擎对比。不支持 Word/Excel/PPT，无需 GPU。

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

- 输出带 bounding box 的 JSON 与结构化 Markdown/HTML，供 RAG 分块与来源引用
- 默认本地确定性模式，hybrid 模式将复杂页面路由到 AI 后端
- 内置 OCR 支持 80+ 语言，可切换 EasyOCR/RapidOCR/Tesseract 等引擎
- 提供 Python、Node.js、Java 三种 SDK 及 LangChain 集成

## 适用场景

- 把论文和报告 PDF 转成 Markdown 供 RAG 分块
- 从扫描件 PDF 中 OCR 提取多语言文本
- 提取带坐标的表格/图片元素用于来源引用
- 提取科学 PDF 中的 LaTeX 公式

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 🔍 **PDF parser for AI data extraction** — Extract Markdown, JSON (with bounding boxes), and HTML from any PDF. #1 i
> L45: |**PDF structure lost during parsing** — wrong reading order, broken tables, no element coordinates|Deterministic l
> L151: Hybrid mode combines fast local Java processing with AI backends. Simple pages stay local (0.02s); complex pages r

## 星数曲线

```mermaid
xychart-beta
    title "opendataloader-project/opendataloader-pdf 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30339 --> 30863
    line [30383, 30384, 30382, 30386, 30404, 30442, 30443, 30446, 30451, 30453, 30459, 30465, 30474, 30476, 30607, 30694, 30743, 30750, 30766, 30794, 30804, 30805, 30807, 30818, 30819, 30820, 30820]
```

2026-12-04 30,383 → 2027-01-02 30,820（+437）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a91ac750422c` · [字段定义](../../DATASET.md)*
