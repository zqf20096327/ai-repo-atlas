# CrispStrobe/CrispSorter

⭐ 16 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/CrispStrobe/CrispSorter) · 个人维护

**本地 LLM 文档整理器：读取 PDF/DOCX/电子书并按作者年份归档**

Rust 桌面应用与 CLI：将 PDF、DOCX、EPUB、PPTX、邮件等文件批量导入，由本地 LLM 抽取 Title/Author/Year 并移动到 Sorted/{Author}/{Year}/{Title} 层级，可保留提取文本。工作流为 Ingest→Analyse→Review→Sort，提供可编辑字段复核、四级 OCR 流水线、全文搜索工作区、音频视频转索引入库。支持 Ollama、mistral.rs、llama.cpp、MLX 等本地后端及多家自选云服务，API key 存于系统钥匙串。通过 cargo feature 开关启用部分 OCR/嵌入能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 抽取元数据并按 Author/Year/Title 层级移动文件，默认数据不出本机
- 四级 OCR（CrispEmbed GGUF / PaddleOCR / ocrs / Tesseract）与可选 Smart OCR 流水线
- 支持 PDF、DOCX、EPUB、PPTX、EML/MBOX、音视频等格式提取与索引
- 本地后端覆盖 Ollama、mistral.rs、llama.cpp、MLX、WebLLM、ONNX Runtime

## 适用场景

- 把堆积的 PDF 和电子书整理成作者/年份目录结构
- 扫描件批量 OCR 并复核识别字段后导出
- 对本地文档库做全文与跨模态检索
- 离线环境批量转录音视频并纳入搜索索引

## 场景标签

`OCR` `文档解析` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **AI-powered document organiser.** Drop in a folder of PDFs, DOCX files, or ebooks — CrispSorter extracts Title, Aut
> L29: 2. **Analyse** — a local (or cloud) LLM reads each document and suggests Title, Author, Year
> L78: |**Ollama**|Easiest option — CrispSorter can start the server for you and pull models|

## 星数曲线

```mermaid
xychart-beta
    title "CrispStrobe/CrispSorter 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-28", "2026-12-31"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-02 13 → 2026-12-31 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `06dd3f99c441` · [字段定义](../../DATASET.md)*
