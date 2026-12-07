# sib-swiss/sparql-llm

⭐ 136 · Jupyter Notebook · MIT · 推送 2026-11-28 · [GitHub](https://github.com/sib-swiss/sparql-llm) · [官网](https://chat.expasy.org) · 组织维护

**为开发者提升 LLM 生成 SPARQL 查询能力的工具包与 MCP 服务器**

面向需要查询 SPARQL 知识图谱的用户与开发者：提供部署于 expasy.org/chat 的聊天 Web 服务、暴露检索/校验/执行工具的 MCP 服务器，以及可复用的 pip 包。核心机制包括从端点元数据（VoID、SPARQL 示例）构建向量索引的 RAG、对联邦 SPARQL 查询的自动解析与校验。要求目标 SPARQL 端点包含 VoID 元数据；另附多个 UniProt、Bgee 等 SIB 生物数据资源的交互式 widget 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供检索示例/类模式与执行 SPARQL 查询的工具
- 基于端点 VoID 元数据的 RAG 与联邦 SPARQL 查询自动校验
- 可容器化部署的聊天系统（Web UI + API + 内嵌向量库）
- pip 包形式的多类元数据加载器，兼容 LangChain 也可独立使用

## 适用场景

- 为机构的多个 SPARQL 端点部署自然语言查询聊天服务
- 在支持 MCP 的客户端中接入 SIB 生物数据查询工具
- 用 pip 包在自己的 LLM 流水线中加入 SPARQL 示例检索与查询校验

## 场景标签

`知识图谱` `RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: This project provides tools to enhance the capabilities of Large Language Models (LLMs) in generating SPARQL queries
> L10: - a **MCP server** exposing tools at **chat.expasy.org/mcp**
> L30: - **MCP server** with tools to help LLM write SPARQL queries for a set of endpoints

## 星数曲线

```mermaid
xychart-beta
    title "sib-swiss/sparql-llm 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-19", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 129 --> 137
    line [130, 132, 133, 134, 135, 134, 135, 136, 136]
```

2026-11-07 130 → 2026-12-07 136（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `4d08f6c7fd99` · [字段定义](../../DATASET.md)*
