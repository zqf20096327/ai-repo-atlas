# oracle/ai-optimizer

⭐ 106 · Python · UPL-1.0 · 推送 2026-12-09 · [GitHub](https://github.com/oracle/ai-optimizer) · [官网](https://www.oracle.com/database/ai-optimizer-toolkit/?source=:ex:tb:::::Githubrepo&SC=:ex:tb:::::Githubrepo&pcode=) · 组织维护

**在 Oracle AI Database 上构建与评测 GenAI 应用的平台**

Oracle 开源的 GenAI 应用构建、测试与评测平台：服务端提供 REST API 与 MCP 端点，可选 Streamlit 客户端用于配置与实验。可移植 AgentSpec 定义加载进 LangGraph 运行时，提供 LLM-only Agent、由 SQLcl MCP 支撑的 NL2SQL Agent、Vector Search RAG 流程及协调两者的路由。模型响应在请求时以 Oracle AI Database 中的私有数据为依据；依赖 Oracle AI Database（含 Free 版）与语言/嵌入模型接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | UPL-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- REST API 与 MCP 端点两种集成方式
- NL2SQL（SQLcl MCP）、Vector Search RAG、LLM-only Agent 及路由协调
- AgentSpec 可移植定义加载进 LangGraph 运行时
- 支持 Docker/Podman、Kubernetes、OCI IaC 部署

## 适用场景

- 基于 Oracle 数据库向量的私有数据 RAG 问答
- 把自然语言查询转为 SQL 并验证
- 对 Q&A 数据集做生成质量评测
- 通过 REST API/MCP 把 Agent 流程接入外部应用

## 场景标签

`RAG` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: The **Oracle AI Optimizer and Toolkit** (the **AI Optimizer**) is an open-source platform for building, testing, an
> L12: The Server exposes a REST API and Model Context Protocol (MCP) endpoint. An optional Streamlit web client provides 

## 星数曲线

```mermaid
xychart-beta
    title "oracle/ai-optimizer 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-27", "2026-12-03", "2026-12-10"]
    y-axis "stars" 102 --> 107
    line [103, 104, 105, 106, 106]
```

2026-11-11 103 → 2026-12-10 106（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cdc36c772745` · [字段定义](../../DATASET.md)*
