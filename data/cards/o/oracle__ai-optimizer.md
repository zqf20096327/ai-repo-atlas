# oracle/ai-optimizer

⭐ 106 · Python · UPL-1.0 · 推送 2026-12-24 · [GitHub](https://github.com/oracle/ai-optimizer) · [官网](https://www.oracle.com/database/ai-optimizer-toolkit/?source=:ex:tb:::::Githubrepo&SC=:ex:tb:::::Githubrepo&pcode=) · 组织维护

**面向开发者的 Oracle AI Database GenAI 应用构建与评测平台**

开源平台，用于构建、测试与评测 GenAI 应用。服务器暴露 REST API 与 MCP 端点，可选 Streamlit 客户端用于配置与实验；可移植的 AgentSpec 定义加载进 LangGraph 运行时，提供纯 LLM agent、基于 SQLcl MCP 的 NL2SQL agent、Vector Search RAG 流程，以及协调两者的路由。运行时在请求时以 Oracle AI Database 中用户可控的私有数据为模型回答提供依据。支持裸机（uv）、容器（Docker/Podman）与 OCI/Kubernetes 部署，前置条件包括 Oracle AI Database、语言与嵌入模型及 SQLcl。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | UPL-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- REST API 与 MCP 端点供外部应用集成
- LangGraph 运行时承载 LLM agent、NL2SQL 与 Vector Search RAG 三类流程
- Giskard v3 测试床检查用于评估 Q&A 数据集
- 支持 OCI GenAI、OpenAI、Cohere、Ollama、vLLM 等多模型提供方与运行时

## 适用场景

- 在 Oracle AI Database 上搭建带私有数据依据的 RAG 应用
- 用自然语言转 SQL 的 agent 查询数据库
- 评测生成或已有的 Q&A 数据集
- 通过 REST API 或 MCP 把 agent 能力接入外部应用

## 场景标签

`RAG` `数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L10: The **Oracle AI Optimizer and Toolkit** (the **AI Optimizer**) is an open-source platform for building, testing, an
> L12: The Server exposes a REST API and Model Context Protocol (MCP) endpoint. An optional Streamlit web client provides 
> L17: - **AI orchestration:** LangChain, LangGraph, LiteLLM, AgentSpec/pyagentspec, and Model Context Protocol (MCP).

## 星数曲线

```mermaid
xychart-beta
    title "oracle/ai-optimizer 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-25"]
    y-axis "stars" 103 --> 107
    line [104, 105, 106, 106]
```

2026-11-26 104 → 2026-12-25 106（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6dc0d42aa338` · [字段定义](../../DATASET.md)*
