# vitali84/pdf-to-csv-table-extactor

⭐ 149 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/vitali84/pdf-to-csv-table-extactor) · [官网](https://tablecsv.com) · 个人维护

**本地 PDF/图片表格提取工具：输出按表头匹配的 CSV/JSON/Markdown**

纯本地运行的 Python 库与 CLI：用 OpenCV 形态学网格检测定位表格，数字 PDF 走 pypdfium2 原生文本快速路径，扫描件/图片自动回退 RapidOCR（ONNX Runtime），自动去斜、去重表头、合并无表头续页，并将表头一致的多页表归组为独立的 schema 匹配 CSV，另支持 JSON、Markdown、DataFrame 输出。内置 50 种 OCR 语言包并可自装模型。支持 CPU/CUDA/ROCm 与多核并行，无需外部 OS 二进制，模型缓存后可离线运行。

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

- 原生文本快速路径 + OCR 自动路由（--text-source auto）
- 多页表头去重与无表头续页自动合并，输出 schema 匹配 CSV
- 50 种内置 OCR 语言包，支持自定义 ONNX 识别模型
- CPU/CUDA/ROCm 加速与多目标 Docker 镜像

## 适用场景

- 把扫描版 PDF 报表批量转成可分析的 CSV
- 处理表头重复/缺失的多页表格文档
- 离线环境中提取含中文/多语言的表格图片

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L11: **100% local, private, zero-config** table extraction powered by a **native OpenCV multi-table engine + PDFium nati
> L41: - **Pluggable & user-installable RapidOCR language packs (50 popular built-in languages + script aliases):**
> L44: - **Hardware acceleration:** Automatic `--device auto|cpu|cuda|rocm` routing, `pdf2csv-tables doctor` diagnostics, 

## 星数曲线

```mermaid
xychart-beta
    title "vitali84/pdf-to-csv-table-extactor 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 140 --> 150
    line [141, 142, 143, 147, 148, 149]
```

2026-11-29 141 → 2026-12-17 149（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8889e0d0bea7` · [字段定义](../../DATASET.md)*
