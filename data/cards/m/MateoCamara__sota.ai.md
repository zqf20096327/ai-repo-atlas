# MateoCamara/sota.ai

⭐ 18 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/MateoCamara/sota.ai) · [官网](https://mateocamara.com/os/sota-ai/index.html) · 个人维护

**研究者用 LLM 检索下载论文并自动生成对比表**

面向研究人员的论文检索与分析工具：从 ArXiv、PubMed、Google Scholar 搜索论文，通过直接链接、深度抓取、Unpaywall/Sci-Hub（默认关闭、需显式开启）多策略下载全文 PDF，再将文本发送给 LLM（OpenAI 云端或本地 Ollama），按用户自定义提取字段（如主要贡献、数据集、精度）返回结构化 JSON，汇总为 Excel 对比表。以 Streamlit 网页界面运行，需 Python 3.8+ 及 OpenAI API Key 或本地 Ollama。附有开发来源论文的引用信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多源检索（ArXiv/PubMed/Google Scholar）与多策略 PDF 下载
- 自定义提取字段的 LLM 结构化分析，输出 Excel 对比表
- 支持本地 Ollama 模型，无需 API key
- Sci-Hub 回退默认关闭，需每会话显式开启并附法律说明

## 适用场景

- 为文献综述批量检索下载论文并提取关键信息
- 用本地模型离线分析论文生成对比表
- 整理多篇论文的方法、数据集与结果到 Excel

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: SOTAi is an intelligent tool designed to automate the retrieval, downloading, and analysis of academic papers. It st
> L17: 3. **Analyze** the content of the papers using OpenAI's GPT models or local models via **Ollama** (configurable). Y
> L37: * **AI Analyzer**: Sends the extracted text to an LLM (OpenAI or Ollama) with a dynamically constructed prompt base

## 星数曲线

```mermaid
xychart-beta
    title "MateoCamara/sota.ai 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-24"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-17 18 → 2026-12-24 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `01903ca8b241` · [字段定义](../../DATASET.md)*
