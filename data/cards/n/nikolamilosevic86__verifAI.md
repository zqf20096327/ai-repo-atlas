# nikolamilosevic86/verifAI

⭐ 80 · Jupyter Notebook · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/nikolamilosevic86/verifAI) · [官网](https://verifai-project.com) · 组织维护

**可验证答案的开源生成式问答引擎，检出幻觉**

VerifAI 是一个带可验证答案的生成式搜索引擎/问答系统：检索相关文档、生成带引用的答案，并用第二个微调模型（基于 DeBERTa，SciFact 微调）核查生成内容是否包含对来源的误述，输出最近似来源句子。词法与语义检索组合，支持索引 txt/md/docx/pptx/pdf/EPUB 本地文件，含用户注册登录与 React 前端。另提供基于 Medline 语料的 BioMed 版本，含独立构建流程。AGPL 许可，由 Bayer 与塞尔维亚 AI 研发研究所共同维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成答案附文档引用，并由微调 NLI 模型标记幻觉/误述
- 词法+语义组合检索，实测索引超 200GB、3000 万文档
- 支持任意 HuggingFace 嵌入模型与 OpenAI API 标准的 LLM 后端
- 提供 BioMed 版本（Medline 语料构建流程）

## 适用场景

- 对本地文档库提问并核验答案是否有出处
- 生物医学领域文献问答
- 部署带引用与幻觉检查的企业内部问答系统

## 场景标签

`语义搜索` `文档问答` `RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L20: VerifAI is a document-based question-answering systems that aims to address problem of hallucinations in generative
> L22: VerifAI is an AI system designed to answer users' questions by retrieving the most relevant documents, generate ans
> L40: * Usage of any LLM that follows OpenAI API standard (deployed using vLLM, Nvidia NIM, Ollama, or via commercial API

## 星数曲线

```mermaid
xychart-beta
    title "nikolamilosevic86/verifAI 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 79 --> 81
    line [80, 80]
```

2026-11-19 80 → 2026-12-18 80（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e6bdfad6f153` · [字段定义](../../DATASET.md)*
