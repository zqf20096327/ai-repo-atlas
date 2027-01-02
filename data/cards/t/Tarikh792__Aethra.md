# Tarikh792/Aethra

⭐ 3 · Python · 推送 2026-11-19 · [GitHub](https://github.com/Tarikh792/Aethra) · 个人维护

**面向 PDF 阅读者的 RAG 文档问答助手，答案附出处**

基于 Python 与 Streamlit 的文档智能应用：上传文本型 PDF 后，经 PyPDF 提取文本、重叠分块、all-MiniLM-L6-v2 嵌入、NumPy 余弦相似度内存检索，再调用 Groq 托管的 GPT-OSS 20B 生成带 chunk 来源引用的回答，检索不到答案时模型会说明。RAG 流水线为自研实现，不依赖高层编排框架。安装需 Python 3.11 与 Groq API key，以 git clone 加 pip 依赖方式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自研 RAG 流水线：分块→嵌入→余弦相似度检索→Groq LLM 生成
- 回答附带来源 chunk 引用，检索无答案时明确告知
- 文档缓存避免重复处理 PDF
- Streamlit 聊天界面，会话内保持聊天记录

## 适用场景

- 上传论文或报告，用自然语言提问并总结关键发现
- 依据文档内容检索特定主题的相关段落
- 作为学习自研 RAG 架构的参考实现

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L6: Aethra is an AI-powered document assistant built with Python, Streamlit, Sentence Transformers, and Groq. It allows 
> L43: |LLM Inference|Groq API|

## 星数曲线

```mermaid
xychart-beta
    title "Tarikh792/Aethra 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a87455405a56` · [字段定义](../../DATASET.md)*
