# NanoNets/docstrange

⭐ 1,592 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/NanoNets/docstrange) · [官网](https://docstrange.nanonets.com/) · 组织维护

**开发者文档解析库：PDF/图片/Office 转 Markdown/JSON 等格式**

DocStrange 是 Nanonets 开发的 Python 库，将 PDF、DOCX、PPTX、XLSX、图片与 URL 转换为 Markdown、JSON、CSV、HTML 输出。核心管线为 OCR→版面检测→表格识别→结构化输出，核心模型为 7B 参数。提供三种使用方式：本地 Web UI（拖拽转换）、Python 库、CLI；处理模式分云端 API（免费额度每月 10000 文档）与 100% 本地运行。本地 GPU 模式需 CUDA 支持；Web UI 首次启动自动下载模型；要求 Python >=3.8。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 PDF/DOCX/PPTX/XLSX/图片/URL 输入，输出 Markdown/JSON/CSV/HTML
- 基于 7B 参数模型与多引擎回退的 OCR 管线
- 提供本地 Web UI、Python 库、CLI 三种使用方式
- 支持按字段或自定义 JSON schema 做结构化抽取

## 适用场景

- 把扫描件、照片或 PDF 转成 LLM 可用的 Markdown 用于 RAG
- 从发票等文档按字段抽取发票号、金额等键值数据
- 本地离线批量转换文档以保护隐私

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L52: `DocStrange` is a Python library for converting a wide range of document formats—including **PDF**, **DOCX**, **PPT
> L29: - Works on GPU or CPU when running locally.
> L54: The library offers both a powerful cloud API and a 100% private, offline mode that runs locally on your GPU. Develo

## 星数曲线

```mermaid
xychart-beta
    title "NanoNets/docstrange 星数(近 13 点)"
    x-axis ["2026-10-18", "2026-10-19", "2026-10-22", "2026-10-23", "2026-10-24", "2026-10-25", "2026-10-26", "2026-11-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1576 --> 1594
    line [1577, 1579, 1580, 1579, 1578, 1577, 1578, 1577, 1590, 1592, 1593, 1592, 1592]
```

2026-10-18 1,577 → 2026-12-27 1,592（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5eda7950b64b` · [字段定义](../../DATASET.md)*
