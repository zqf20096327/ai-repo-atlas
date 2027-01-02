# MasirJafri1/AI-Chatbots-and-Agents

⭐ 18 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/MasirJafri1/AI-Chatbots-and-Agents) · 个人维护

**面向开发者的 11 个可直接运行的 AI agent/聊天机器人示例集**

包含 11 个自包含的 AI agent 与聊天机器人项目，覆盖 GitHub 仓库问答、arXiv 论文检索、CSV 数据分析、新闻稿生成、简历 ATS 分析、自然语言转 SQL、多 PDF 问答、多语言发票信息提取、视频与网页摘要、带记忆的有状态聊天及简历评审 API。各项目独立提供 requirements.txt、agent.json 清单与 .env.example，需自行申请对应 API key；其中简历评审项目提供 Docker Compose 部署。README 说明不保证与所有当前模型及依赖版本兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个自包含 agent 项目，各有独立依赖、agent.json 清单与 .env.example
- 支持 git sparse-checkout 按需拉取单个 agent
- 涵盖 RAG、视觉模型、多 agent 协作（CrewAI）与有状态记忆（LangGraph+SQLite checkpoint）
- 部分项目带离线测试

## 适用场景

- 学习不同框架（LangChain/CrewAI/LangGraph/Agno/Embedchain）下 agent 的实现方式
- 对公开 GitHub 仓库进行对话式代码问答
- 上传多份 PDF 做语义检索问答
- 用自然语言查询数据库生成 SQL

## 场景标签

`Agent 框架` `多智能体` `RAG` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L16: This repository showcases various AI agents and chatbots designed to solve real-world problems across different dom
> L32: |**Chat with GitHub Agent**|Code Repository Q&A|RAG-based agent that enables conversational interaction with GitHub
> L121: ### Install Dependencies for a Specific Agent

## 星数曲线

```mermaid
xychart-beta
    title "MasirJafri1/AI-Chatbots-and-Agents 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-30 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6978c8339abb` · [字段定义](../../DATASET.md)*
