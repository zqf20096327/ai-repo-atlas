# vitali84/pdf-to-csv-table-extactor

⭐ 152 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/vitali84/pdf-to-csv-table-extactor) · [官网](https://tablecsv.com) · 个人维护

**本地运行的 PDF/图片表格提取库，输出 CSV/JSON/Markdown**

本地 Python 库与 CLI，从数字 PDF、扫描 PDF 和图片中提取表格，导出 CSV、JSON、Markdown 或 DataFrame。数字页通过 pypdfium2 直接读取文本层词框，扫描页与无边框表格走 ONNX 方向分类与视觉布局检测（约 6.8 MB/40 MB 模型）配合 OpenCV 网格与 RapidOCR；支持 51 种语言的 OCR 包、跨页同构表格合并、欧洲数字归一化与 CWE-1236 公式转义，模型缓存后可离线运行。另有 Rust 单二进制实现与基于该包的 tablecsv.com 前端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数字 PDF 文本层快速路径（0 ms ML 开销）与扫描/图片的 ONNX 布局+RapidOCR 路径
- 跨页同构表格自动合并为单个 CSV，无关表格分文件输出
- 内置 51 种语言 OCR 包（含 4 种 RTL 脚本），模型缓存后可完全离线运行
- 输出 CSV/ZIP/JSON/Markdown/DataFrame/Polars，含置信度追踪与 --strict 校验

## 适用场景

- 把扫描版报表或图片中的表格批量转成结构化 CSV
- 为 RAG 流水线预处理 PDF 文档中的表格数据
- 离线环境下处理含敏感信息的本地文档表格

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: Lightweight, local Python library and CLI for extracting tables from digital PDFs, scanned PDFs, and images into CSV
> L10: Digital pages read word boxes directly from the PDF text layer via `pypdfium2` with `0 ms` ML overhead on clean bor
> L62: - Built-in OCR packs cover 51 languages across 15 RapidOCR script models plus a built-in Hebrew (`he`) SVTRv2 model

## 星数曲线

```mermaid
xychart-beta
    title "vitali84/pdf-to-csv-table-extactor 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 140 --> 153
    line [141, 142, 143, 147, 148, 149, 150, 151, 152, 152]
```

2026-11-29 141 → 2026-12-28 152（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `855b172725ed` · [字段定义](../../DATASET.md)*
