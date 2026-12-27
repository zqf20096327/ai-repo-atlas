# vitali84/pdf-to-csv-table-extactor

⭐ 152 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vitali84/pdf-to-csv-table-extactor) · [官网](https://tablecsv.com) · 个人维护

**本地运行的 PDF/图像表格提取库：输出 CSV/JSON/Markdown**

本地 Python 库与 CLI，从数字 PDF、扫描 PDF 和图像中提取表格，输出 CSV、JSON、Markdown 或 DataFrame。数字页经 pypdfium2 直接读取文本层；扫描页与无边框表格运行 ONNX 方向分类与布局检测，配合 OpenCV 网格与 RapidOCR。跨页匹配的表按 schema 合并为一个 CSV，支持 51 种语言的 OCR 包、欧洲数字规范化、CWE-1236 公式转义与 --strict 校验。依赖 onnxruntime，不要求 PyTorch、Java、Ghostscript、Poppler 或 Tesseract。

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

- 数字 PDF 文本层快速路径与扫描页 ONNX 布局检测 + RapidOCR 双通道
- 跨页表格按 schema 自动合并，无关表格分文件输出
- 内置 51 种语言 OCR 包，含 4 种 RTL 脚本，可预装离线运行
- 输出 CSV/ZIP/JSON/Markdown/DataFrame/Polars，含置信度跟踪与 --strict 退出码校验

## 适用场景

- 将扫描件和图像中的表格批量转为结构化 CSV
- 为 RAG 流程把 PDF 表格内容转成可检索文本
- 离线环境处理含阿拉伯语/波斯语等 RTL 文本的文档
- 多页报告表格自动合并为单一数据文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: Lightweight, local Python library and CLI for extracting tables from digital PDFs, scanned PDFs, and images into CSV
> L10: Digital pages read word boxes directly from the PDF text layer via `pypdfium2` with `0 ms` ML overhead on clean bor

## 星数曲线

```mermaid
xychart-beta
    title "vitali84/pdf-to-csv-table-extactor 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-27"]
    y-axis "stars" 140 --> 153
    line [141, 142, 143, 147, 148, 149, 150, 151, 152]
```

2026-11-29 141 → 2026-12-27 152（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `08ca93cc5d86` · [字段定义](../../DATASET.md)*
