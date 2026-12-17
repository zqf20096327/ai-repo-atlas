# SdSarthak/AegisAI

⭐ 103 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/SdSarthak/AegisAI) · [官网](https://github.com/SdSarthak/AegisAI) · 个人维护

**开源 AI 治理合规平台：EU AI Act 合规、LLM 防护与法规问答**

面向 AI 系统开发与合规团队的全栈平台，三个模块：合规引擎负责登记 AI 系统、按 EU AI Act 划分四级风险并生成技术文档/风险评估/符合性声明（PDF 导出）；LLM Guard 用正则加 DeBERTa-v3 分类器做实时提示注入检测，带每用户限流与独立 SDK；RAG 模块对上传的法规 PDF 做检索问答并附条文引用，知识库初始为空。技术栈 FastAPI+React+PostgreSQL，LLM 走 OpenAI 兼容接口，支持 Ollama 本地免 key 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EU AI Act 风险分类（Minimal/Limited/High/Unacceptable）与合规文档 PDF 导出
- LLM Guard：regex + DeBERTa-v3 提示注入检测与每用户限流
- RAG 法规问答：流式输出、条文/段落结构化引用、每用户独立 FAISS 索引
- Docker Compose 一键部署，附 Kubernetes HPA 配置与 MCP server

## 适用场景

- 为公司内部 AI 系统登记并生成 EU AI Act 合规文档
- 给自建的 LLM API 加一层提示注入检测和限流
- 对 EU AI Act / GDPR / ISO 42001 上传原文后做检索问答
- 免费 T4 GPU 上微调法规问答模型（官方 Colab notebook）

## 场景标签

`RAG` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L3: **Open-source AI Governance, Risk & Compliance (AI-GRC) Platform**
> L25: **AegisAI is the open-source alternative** — a full-stack platform that combines three things into one:
> L30: |**LLM Guard**|Real-time prompt injection detection using regex + DeBERTa-v3 ML classifier — protect your LLM APIs 

## 星数曲线

```mermaid
xychart-beta
    title "SdSarthak/AegisAI 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-17"]
    y-axis "stars" 101 --> 104
    line [102, 103, 103]
```

2026-12-03 102 → 2026-12-17 103（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `1a725cdc12d7` · [字段定义](../../DATASET.md)*
