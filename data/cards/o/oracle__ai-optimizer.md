# oracle/ai-optimizer

⭐ 105 · Python · UPL-1.0 · 推送 2026-11-30 · [GitHub](https://github.com/oracle/ai-optimizer) · [官网](https://www.oracle.com/database/ai-optimizer-toolkit/?source=:ex:tb:::::Githubrepo&SC=:ex:tb:::::Githubrepo&pcode=) · 组织维护

**基于 Oracle AI Database 构建/测试/评估 GenAI 应用的平台**

开源的 GenAI 应用构建、测试与评估平台：Server 暴露 REST API 与 MCP 端点，可选 Streamlit Web 客户端用于配置与实验。通过可移植的 AgentSpec 定义加载到 LangGraph 运行时，提供 LLM-only agent、基于 SQLcl MCP 的 NL2SQL agent 与 Vector Search RAG 流程，并由路由器协调后两者。模型响应在请求时以 Oracle AI Database 中受控的私有数据为依据。支持裸金属、容器、OCI 与 Kubernetes 部署，需要 Oracle AI Database 与语言/嵌入模型访问。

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

- REST API 与 MCP 端点，供外部应用集成
- 三种 AgentSpec 流程：LLM-only agent、NL2SQL agent、Vector Search RAG，含组合路由
- 文档切分与嵌入、向量库刷新、系统提示词管理、Q&A 数据集评估
- Oracle Deep Data Security 策略应用与 Giskard v3 测试检查

## 适用场景

- 在 Oracle AI Database 上搭建受私有数据约束的 RAG 应用
- 通过自然语言转 SQL 查询企业数据库
- 评估生成或已有的 Q&A 数据集质量
- 以 REST/MCP 将 agent 能力接入外部系统

## 场景标签

`RAG` `数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L10: The **Oracle AI Optimizer and Toolkit** (the **AI Optimizer**) is an open-source platform for building, testing, an
> L12: The Server exposes a REST API and Model Context Protocol (MCP) endpoint. An optional Streamlit web client provides 
> L17: - **AI orchestration:** LangChain, LangGraph, LiteLLM, AgentSpec/pyagentspec, and Model Context Protocol (MCP).

## 星数曲线

```mermaid
xychart-beta
    title "oracle/ai-optimizer 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-27", "2026-12-02"]
    y-axis "stars" 101 --> 106
    line [102, 103, 102, 103, 104, 105, 105]
```

2026-10-30 102 → 2026-12-02 105（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `4f6c4b23643b` · [字段定义](../../DATASET.md)*
