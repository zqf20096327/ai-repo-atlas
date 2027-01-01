# vitali84/pdf-to-csv-table-extactor

⭐ 152 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/vitali84/pdf-to-csv-table-extactor) · [官网](https://tablecsv.com) · 个人维护

**本地运行的 Python/CLI 工具：从 PDF 与图片提取表格为 CSV/JSON/Markdown**

纯本地运行的 Python 库与 CLI：对数字 PDF 直接读取文本层词框（pypdfium2 快速路径），对扫描件、图片、混合页运行 ONNX 方向分类与版面检测模型，配合 OpenCV 网格与 RapidOCR 完成表格识别，输出 CSV、JSON、Markdown、DataFrame 与 Polars。跨页同构表格自动合并，支持 51 种语言 OCR、欧洲数字归一化、CWE-1236 公式转义、--strict 校验。模型可预装后完全离线运行。另提供独立 Rust 实现与 tablecsv.com 浏览器前端。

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

- 数字 PDF 文本层快速路径，无神经网络开销
- ONNX 方向分类（约6.8MB）+ 视觉版面检测（约40MB INT8）+ RapidOCR 处理扫描件与图片
- 51 种语言 OCR 包，含 4 种 RTL 文字，支持 --lang auto 与离线缓存
- 跨页 schema 合并、多分隔符 CSV 导出与 --strict 退出码校验

## 适用场景

- 把扫描版 PDF 报告批量转成结构化 CSV
- 为 RAG 流程将表格型文档离线转换为文本格式
- 处理多页表格并按 schema 自动合并为单一文件
- 在无 GPU、无 Java/Poppler 等系统依赖的环境中运行提取

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L8: Lightweight, local Python library and CLI for extracting tables from digital PDFs, scanned PDFs, and images into CSV
> L10: Digital pages read word boxes directly from the PDF text layer via `pypdfium2` with `0 ms` ML overhead on clean bor
> L59: - `--layout auto` (default) skips visual ONNX models (`0 ms` overhead) on clean pure-digital bordered PDF pages and

## 星数曲线

```mermaid
xychart-beta
    title "vitali84/pdf-to-csv-table-extactor 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-27", "2027-01-01"]
    y-axis "stars" 140 --> 153
    line [141, 142, 143, 147, 148, 149, 150, 151, 152, 152]
```

2026-11-29 141 → 2027-01-01 152（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `271263026fa6` · [字段定义](../../DATASET.md)*
