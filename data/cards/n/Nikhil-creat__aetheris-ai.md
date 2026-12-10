# Nikhil-creat/aetheris-ai

⭐ 4 · HTML · MIT · 推送 2026-10-28 · [GitHub](https://github.com/Nikhil-creat/aetheris-ai) · [官网](https://aetheris-ai.23641a05k6.workers.dev/) · 个人维护

**面向开发者的多模态 agentic AI 平台（网关/RAG/Agent 集群）**

以 FastAPI 后端与 Docker 部署的多模态 agentic AI 平台，包含：自动检测 Groq 与 Gemini 当前模型并在两者间故障切换的网关；Qdrant 向量加关键词的混合 RAG（返回来源）；Neo4j 或内存中的时序知识图谱；四角色 LangGraph agent 集群与 LLM 评分；可选 PyTorch CNN 视觉构建；供 Claude Desktop / Cursor 调用的 token 保护 MCP 服务；含 CSP、限流、加密保险库与防篡改审计日志的安全层。提供在线演示页面与 REST API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Groq + Gemini 网关自动检测模型并在其间故障切换
- Qdrant 向量 + 关键词的混合 RAG，返回来源
- 四角色 LangGraph agent 集群与 LLM judge 评分
- JSON-RPC MCP 工具接入 Claude Desktop / Cursor

## 适用场景

- 搭建带模型故障切换的多提供商 LLM 网关
- 构建带来源引用的混合检索问答系统
- 为 Claude Desktop 或 Cursor 提供 token 保护的 MCP 工具服务

## 场景标签

`Agent 框架` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: Sovereign multi-modal agentic AI platform: a Groq + Gemini gateway with automatic model detection, hybrid RAG, a tem
> L14: |Gateway|Auto-detects current Groq and Gemini models, fails over between them|
> L19: |MCP|JSON-RPC tools for Claude Desktop / Cursor, token-protected|

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/aetheris-ai 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3ad16d8370a8` · [字段定义](../../DATASET.md)*
