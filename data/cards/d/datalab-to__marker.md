# datalab-to/marker

⭐ 41,316 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/datalab-to/marker) · [官网](https://www.datalab.to) · 组织维护

**将 PDF 等文档转换为 Markdown/JSON 的工具，供需要文档解析的用户**

Marker 将 PDF、图片、PPTX、DOCX、XLSX、HTML、EPUB 转换为 markdown、JSON、chunks 与 HTML，支持表格、公式、行内数学、链接、代码块等格式，并提取图片、去除页眉页脚。提供四种模式：no_ocr、fast（CPU/MPS 默认）、balanced（GPU 默认，按页面类型路由到 Surya 2.5 VLM）、vllm（全页 VLM OCR）。可选 --use_llm 标志接入 LLM 提升输出质量。代码 Apache 2.0，模型权重采用修改版 Open Rail-M 许可（研究/个人/小型初创免费，商业使用需另行购买）。pip 安装，内置 web 查看器。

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

- 支持 PDF/图片/PPTX/DOCX/XLSX/HTML/EPUB 多格式输入，输出 markdown/JSON/chunks/HTML
- 四种转换模式按硬件与文档类型选择，支持 GPU、CPU、MPS
- --use_llm 可选标志配合 Gemini/Claude/OpenAI 兼容/Azure/Vertex/OpenRouter/Ollama 等后端
- 内置交互式 web 查看器，逐页检查布局块、阅读顺序与渲染结果

## 适用场景

- 把论文、教材等 PDF 批量转成 Markdown 供下游处理
- 提取含表格、公式、扫描页文档的结构化 JSON
- 在无 GPU 的笔记本或 CI 环境运行本地文档转换

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L19: Marker converts documents to markdown, JSON, chunks, and HTML quickly and accurately.
> L27: - Works on GPU, CPU, or MPS
> L118:  - `balanced` (default on **GPU**) uses smart routing: `pdftext` + Indra ONNX layout on clean Latin prose pages, a

## 星数曲线

```mermaid
xychart-beta
    title "datalab-to/marker 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 40989 --> 41345
    line [41018, 41037, 41084, 41087, 41095, 41111, 41120, 41140, 41158, 41174, 41186, 41189, 41196, 41204, 41226, 41233, 41237, 41245, 41254, 41266, 41272, 41291, 41293, 41296, 41307, 41308, 41316]
```

2026-11-24 41,018 → 2026-12-23 41,316（+298）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bccd2fc5d5a8` · [字段定义](../../DATASET.md)*
