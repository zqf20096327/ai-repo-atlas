# pymupdf/langchain-pymupdf4llm

⭐ 24 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/pymupdf/langchain-pymupdf4llm) · 组织维护

**将 PyMuPDF4LLM 接入 LangChain 的 PDF 文档加载器集成包**

把 PyMuPDF4LLM 封装为 LangChain 的 document loader 与 parser：将 PDF 内容（标准文本、表格、页眉、列表、代码块、多栏页、图片与矢量图形）提取为 Markdown，供 LLM 与 RAG 工作流使用。要求 Python 3.11+、LangChain Core v1.0+、PyMuPDF v2.2+，版本号跟随所适配的 PyMuPDF 版本。提供可选的图像描述解析（依赖 langchain-community 的 LLMImageBlobParser）、OCR 开关与页脚过滤选项。本包随 PyMuPDF 栈以 AGPL-3.0-only 分发，商业用途需向 Artifex 另购许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 提取为 Markdown，覆盖表格、多栏、代码块、图片与矢量图形
- 提供 LangChain loader 与 parser 双 API，支持 lazy_load 流式读取
- 可选图像解析：调用模型生成图像描述替代文件名引用
- OCR 开关（rapidocr）与页脚/页码过滤选项

## 适用场景

- 为 RAG 系统准备 PDF 知识库文档
- 在 LangChain 管道中批量加载并解析 PDF
- 需要保留表格与多栏版面的 PDF 内容抽取

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: An independent LangChain integration package connecting PyMuPDF4LLM to LangChain
> L19: `langchain-pymupdf4llm` integrates PyMuPDF4LLM with LangChain as a document
> L209: by Artifex under AGPL/commercial terms. Because this integration wraps that stack directly, this repository is dis

## 星数曲线

```mermaid
xychart-beta
    title "pymupdf/langchain-pymupdf4llm 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `01a5addc75f7` · [字段定义](../../DATASET.md)*
