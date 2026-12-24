# vitali84/pdf-to-csv-table-extactor

⭐ 150 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vitali84/pdf-to-csv-table-extactor) · [官网](https://tablecsv.com) · 个人维护

**本地运行的 Python PDF/图片表格提取工具，输出 CSV/JSON/Markdown**

以 Python 库和 CLI 形式提供的本地表格提取工具：数字 PDF 走 pypdfium2 文本层快速路径；扫描件、图片、无框线表格走 ONNX 方向分类与版面检测模型加 OpenCV 网格与 RapidOCR。支持跨页同 schema 表格合并、51 种语言 OCR、欧洲数字规范化与 CWE-1236 公式转义导出，模型缓存后可完全离线运行。要求 Python 3.11–3.14，不依赖 PyTorch、Java、Ghostscript、Poppler 或 Tesseract。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数字 PDF 走 pypdfium2 文本层，扫描/图片走 ONNX 版面检测 + RapidOCR
- 跨页同 schema 表格自动合并为单个 CSV，无关表格分文件输出
- 内置 51 种语言 OCR 包（含 4 种 RTL 脚本），模型可预装离线运行
- 输出 CSV/ZIP/JSON/Markdown/DataFrame，支持 --strict 校验与逐格置信度

## 适用场景

- 把扫描版报表和图片中的表格批量转成结构化 CSV
- 为 RAG 流程把 PDF 文档表格转为 Markdown/JSON
- 无外网环境下本地提取多语言（含阿拉伯语/波斯语）表格
- 将多页同结构表格合并成单一数据集

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: Lightweight, local Python library and CLI for extracting tables from digital PDFs, scanned PDFs, and images into CSV
> L10: Digital pages read word boxes directly from the PDF text layer via `pypdfium2` with `0 ms` ML overhead on clean bor
> L57: - `--layout auto` (default) skips visual ONNX models (`0 ms` overhead) on clean pure-digital bordered PDF pages and

## 星数曲线

```mermaid
xychart-beta
    title "vitali84/pdf-to-csv-table-extactor 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24"]
    y-axis "stars" 140 --> 151
    line [141, 142, 143, 147, 148, 149, 150, 150]
```

2026-11-29 141 → 2026-12-24 150（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `80aa9fa945b7` · [字段定义](../../DATASET.md)*
