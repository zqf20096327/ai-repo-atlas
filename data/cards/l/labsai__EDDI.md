# labsai/EDDI

⭐ 431 · Java · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/labsai/EDDI) · [官网](https://eddi.technology) · 组织维护

**企业自托管 AI agent 管理系统：运行、限权、审批、审计**

一个部署在自有服务器上的 AI agent 管理服务：agent 以版本化 JSON 配置定义（模型、提示词、工具、知识、审批门槛），单个 Docker 镜像提供 REST API、管理后台与聊天 UI。支持 19 家模型提供商与本地模型、RAG（8 种嵌入、6 种向量库）、跨会话记忆、多 agent 群组讨论；工具调用需经速率限制与成本预算约束，关键步骤可设人工审批，全流程写入 HMAC 签名的只增审计账本。面向需要治理与合规的企业用户，支持 MCP/A2A/OpenAI 兼容协议接入已有助手。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 即配置：模型、提示词、工具、知识均为版本化 JSON，可 diff 与导出 ZIP
- 19 家模型提供商含本地 Ollama，外加任意 OpenAI 兼容端点
- 审批门槛（每轮/每工具调用/群组阶段）与 HMAC 签名的只增审计账本
- RAG：8 种嵌入提供商、6 种向量库、网页爬虫与 SharePoint/Google Shared Drives 接入

## 适用场景

- 在企业自有服务器上托管可治理的 AI agent 团队
- 为关键操作设置人工审批并保留每步审计记录
- 通过 MCP 把 ChatGPT/Claude/Cursor 等现有助手接入受治理的 agent
- 满足 GDPR/CCPA 数据删除导出与 HIPAA/EU AI Act 部署指引需求

## 场景标签

`多智能体` `Agent 框架` `RAG` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent management system.** Run teams of AI agents on your own infrastructure, limit what they 
> L21: - **Run.** Agents work alone or as a team, with any of 19 model providers, local models included, on your own serve
> L29: - **Open protocols.** EDDI is an MCP server (149 tools) and an MCP client, speaks A2A, and can serve deployed agent

## 星数曲线

```mermaid
xychart-beta
    title "labsai/EDDI 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 390 --> 434
    line [393, 394, 416, 421, 422, 423, 424, 425, 426, 427, 428, 429, 431, 431]
```

2026-12-02 393 → 2026-12-31 431（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a045298b6aa8` · [字段定义](../../DATASET.md)*
