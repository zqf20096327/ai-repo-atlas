# df0-io/df0

⭐ 119 · C++ · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/df0-io/df0) · [官网](https://df0.io) · 个人维护

**本地优先的 C++20 数据处理 SDK：解析、OCR、AI 步骤可嵌入管线**

可嵌入 C++20 应用的数据处理 SDK，提供可组合的管线构件：摄取文件/邮箱/归档/HTTP/JSON/XML/CSV，经格式检测、解析器、OCR 与文档元素抽取做结构化，再用过滤器、翻译、分类、实体抽取、情感分析、嵌入等变换，导出为文本/HTML/CSV 或通过 HTTP 输出。默认本地运行，OCR 支持 100+ 语言；本地 AI 通过可选的 llama.cpp 构建特性接入，云 AI（OpenAI）仅在显式添加管线步骤时调用。部分能力（如 DICOM 解析）为商业库，数据库/ERP 连接器在路线图中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- operator| 组合管线，编译进宿主 C++20 应用
- 支持 DOCX/PDF/PST/ZIP/iWork 等多格式解析与 100+ 语言 OCR
- 本地 AI 经 llama.cpp 可选构建特性接入，云 AI 需显式管线步骤
- 依赖注入审计器与 strict/relaxed 安全策略

## 适用场景

- 在本地离线环境中批量解析文档、邮箱与归档
- 为 LLM 训练/嵌入/RAG 准备结构化语料
- 合规审计场景下处理不可信输入并输出审计信息

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: DF-0 is an embeddable software development kit (SDK): a set of reusable C++ building blocks for building data-proces
> L17: - **Transform** data with filters, translations, summaries, classification, entity extraction, sentiment analysis, 
> L128: - **Llama.cpp Integration** (optional `local-ai-llama` feature): The SDK integrates seamlessly with llama.cpp, all

## 星数曲线

```mermaid
xychart-beta
    title "df0-io/df0 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 118 --> 120
    line [119, 119]
```

2026-11-25 119 → 2026-12-24 119（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `88276e775962` · [字段定义](../../DATASET.md)*
