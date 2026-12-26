# vitali84/pdf-to-csv-table-extactor

⭐ 151 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vitali84/pdf-to-csv-table-extactor) · [官网](https://tablecsv.com) · 个人维护

**本地运行的 Python PDF/图片表格提取库，输出 CSV/JSON/Markdown**

纯本地运行的 Python 库与 CLI，将数字 PDF、扫描 PDF 与图片中的表格提取为 CSV、JSON、Markdown 或 DataFrame。数字页经 pypdfium2 直接读取文本层词框；扫描页与图片走 ONNX 方向分类与版面检测，配合 OpenCV 网格与 RapidOCR 识别。支持跨页同 schema 表格合并、51 种语言 OCR、欧洲数字规范化、CWE-1236 公式转义与 --strict 校验。模型可预下载实现完全离线运行；无 PyTorch、Java、Poppler 等外部依赖。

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

- 数字 PDF 文本层快速路径与扫描页 ONNX 版面检测+RapidOCR 双通道
- 跨页匹配表格按 schema 自动合并为单一 CSV
- 内置 51 种语言 OCR 包（含 4 种 RTL 脚本），可完全离线运行
- 导出支持分隔符配置、欧洲数字规范化与公式注入防护

## 适用场景

- 把扫描件或 PDF 报告中的表格批量转成 CSV 供数据分析
- 离线环境下批量提取多语言（含阿拉伯语等 RTL）文档表格
- 为 RAG 流程将 PDF 表格转为 Markdown/JSON 结构化数据

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: Lightweight, local Python library and CLI for extracting tables from digital PDFs, scanned PDFs, and images into CSV
> L10: Digital pages read word boxes directly from the PDF text layer via `pypdfium2` with `0 ms` ML overhead on clean bor

## 星数曲线

```mermaid
xychart-beta
    title "vitali84/pdf-to-csv-table-extactor 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 140 --> 152
    line [141, 142, 143, 147, 148, 149, 150, 151, 151]
```

2026-11-29 141 → 2026-12-26 151（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5f51fd01bef5` · [字段定义](../../DATASET.md)*
