# SdSarthak/AegisAI

⭐ 104 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/SdSarthak/AegisAI) · [官网](https://github.com/SdSarthak/AegisAI) · 组织维护

**给 AI 系统团队提供开源 EU AI Act 合规、LLM 防护与法规问答平台**

全栈 AI 治理/风险/合规平台，含三模块：合规引擎登记 AI 系统并按 EU AI Act 做风险分级、生成技术文档/风险评估/符合性声明并导出 PDF；LLM Guard 用 regex + DeBERTa-v3 分类器做实时 prompt injection 检测并提供独立 SDK；RAG 模块支持对 EU AI Act、GDPR、ISO 42001 等法规 PDF 的自然语言问答（知识库初始为空，需自行上传）。后端 FastAPI+PostgreSQL，前端 React，支持 Docker Compose、本地 Ollama 无 API key 运行，提供在线演示站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 合规引擎按 EU AI Act 做四级风险分类并生成合规文档导出 PDF
- LLM Guard 以 regex + DeBERTa-v3 检测 prompt injection，含限流与 SDK
- RAG 问答支持流式输出与结构化条款引用，每用户独立 FAISS 索引
- 提供 Colab 笔记本微调 Llama-3.2-3B QLoRA 法规问答模型

## 适用场景

- 为企业 AI 系统登记并评估 EU AI Act 风险等级、生成合规文档
- 给自己的 LLM API 加一层 prompt injection 检测与限流
- 上传法规 PDF 后用自然语言查询合规条款

## 场景标签

`RAG` `网络安全` `微调` · 领域:知识与检索

## 证据(README 行号)

> L27: **AegisAI is the open-source alternative** — a full-stack platform that combines three things into one:
> L31: |**Compliance Engine**|Register AI systems, classify EU AI Act risk (Minimal / Limited / High / Unacceptable), gene
> L32: |**LLM Guard**|Real-time prompt injection detection using regex + DeBERTa-v3 ML classifier — protect your LLM APIs 
> L33: |**RAG Intelligence**|Ask natural language questions about EU AI Act, GDPR, ISO 42001 — grounded answers from regul

## 星数曲线

```mermaid
xychart-beta
    title "SdSarthak/AegisAI 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-27", "2027-01-02"]
    y-axis "stars" 101 --> 105
    line [102, 103, 104, 104]
```

2026-12-03 102 → 2027-01-02 104（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `92f47c3319ff` · [字段定义](../../DATASET.md)*
