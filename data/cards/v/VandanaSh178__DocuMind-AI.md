# VandanaSh178/DocuMind-AI

⭐ 9 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/VandanaSh178/DocuMind-AI) · [官网](https://documind-ai-snowy.vercel.app) · 个人维护

**基于 RAG 的 PDF 文档问答助手，回答带页码引用**

React 前端 + FastAPI 后端的文档问答应用：用户上传 PDF，PyPDF 抽取文本并按 1000 字符/200 重叠切块，FastEmbed（BAAI/bge-small-en-v1.5）生成 384 维向量存入 Qdrant Cloud；提问时检索 top 10 片段，经 Cohere Rerank v3.5 筛选并过滤低分片段，交由 Groq 托管的 openai/gpt-oss-120b 生成限定于文档上下文的答案，附文件名与页码引用。需 Qdrant/Groq/Cohere 账号与 API key；仅支持 PDF，无会话记忆与用户认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 上传→切块→向量检索→重排→生成答案的完整 RAG 流水线
- 答案附来源引用：PDF 文件名、页码与检索片段
- 低分片段过滤（rerank 分数 < 0.15）与无答案兜底响应
- 文档管理与响应耗时/token 消耗指标

## 适用场景

- 上传 PDF 后用自然语言提问获取带出处的答案
- 对简历等文档做信息抽取式问答
- 部署为个人或团队的文档问答服务

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: An AI-powered document assistant that allows users to upload PDF documents and ask questions in natural language. It
> L20: - **Grounded AI Answers:** Generate context-aware answers using Groq LLM.
> L243: The Groq-hosted `openai/gpt-oss-120b` model generates answers using the retrieved document context.

## 星数曲线

```mermaid
xychart-beta
    title "VandanaSh178/DocuMind-AI 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 6 --> 10
    line [7, 9, 9]
```

2026-12-16 7 → 2026-12-26 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `80125b8dacc2` · [字段定义](../../DATASET.md)*
