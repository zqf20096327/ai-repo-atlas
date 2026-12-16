# datalab-to/marker

⭐ 41,266 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/datalab-to/marker) · [官网](https://www.datalab.to) · 组织维护

**将 PDF/文档转换为 markdown、JSON、HTML 的解析工具**

Marker 由 Datalab 开发，将 PDF、图片、PPTX、DOCX、XLSX、HTML、EPUB 等文档转换为 markdown、JSON、chunks 与 HTML，处理表格、公式、行内数学、链接、代码块，提取图片并去除页眉页脚。提供四种运行模式：no_ocr、fast（CPU/MPS 默认）、balanced（GPU 默认，混合路由）、vllm（全页 VLM OCR），后两者通过本地 Surya 推理服务器运行，可选用 vLLM 或 llama.cpp 后端。可通过 --use_llm 标志配合外部 LLM 提升表格合并、公式与表单处理效果。代码为 Apache 2.0，模型权重采用修改版 AI Pubs Open Rail-M 许可，超出研究/个人/小规模创业范围的商用需另行付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 PDF、图片、PPTX、DOCX、XLSX、HTML、EPUB 输入，输出 markdown/JSON/HTML/chunks
- 四种模式按设备自适应：no_ocr、fast（CPU/MPS）、balanced（GPU）、vllm
- --use_llm 可配合 Gemini、Claude、OpenAI 兼容、Ollama 等后端提升精度
- 内置交互式 web 查看器，可逐页检查布局块与转换结果

## 适用场景

- 将论文、教材等 PDF 批量转为 markdown 供后续处理
- 将扫描件与含公式的文档转成结构化 JSON
- 通过本地 web 查看器检查文档解析的布局与阅读顺序
- 为 AI agent 提供文档解析 API（--stdout 输出接入管道）

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L19: Marker converts documents to markdown, JSON, chunks, and HTML quickly and accurately.
> L21: - Converts PDF, image, PPTX, DOCX, XLSX, HTML, EPUB files in all languages
> L68: For the highest accuracy, pass the `--use_llm` flag to use an LLM alongside marker. This will do things like merge 

## 星数曲线

```mermaid
xychart-beta
    title "datalab-to/marker 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 40931 --> 41296
    line [40961, 40980, 40988, 41000, 41011, 41018, 41037, 41084, 41087, 41095, 41111, 41120, 41140, 41158, 41174, 41186, 41189, 41196, 41204, 41226, 41233, 41237, 41245, 41254, 41266]
```

2026-11-18 40,961 → 2026-12-16 41,266（+305）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ec155bd34490` · [字段定义](../../DATASET.md)*
