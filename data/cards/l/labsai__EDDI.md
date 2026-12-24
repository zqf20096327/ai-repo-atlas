# labsai/EDDI

⭐ 426 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/labsai/EDDI) · [官网](https://eddi.technology) · 组织维护

**企业自托管 AI agent 管理服务器：运行、限权、审批与审计**

EDDI 是部署在自有基础设施上的 agent 管理服务器：agent 以版本化 JSON 配置定义模型、提示词、工具、知识与审批门槛，而非代码。支持 19 个模型提供商（含本地 Ollama）、多智能体群组讨论、RAG、持久记忆、人审门槛与 HMAC 签名的 append-only 审计台账，内置 GDPR/CCPA 删除导出。通过 MCP 服务器/客户端、A2A 与 OpenAI 兼容 /v1 API 接入外部助手。单 Docker 镜像提供 REST API、管理面板与聊天 UI，亦支持 Kubernetes/OpenShift 与 Helm。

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

- agent 即配置：模型、提示词、工具、知识库均为版本化 JSON，可 diff 与导出 ZIP
- MCP 服务器（144 工具）与客户端、A2A、OpenAI 兼容 API 三种协议接入
- 审批门槛覆盖整轮对话、单次工具调用与群组讨论阶段
- append-only 审计台账、信封加密密钥库与成本预算/配额

## 适用场景

- 在企业自有服务器上运行受治理约束的 AI agent
- 关键决策与工具调用前要求人工审批并留存审计记录
- 通过 Claude、Cursor 等 MCP 客户端远程创建和运维 agent
- 部署多智能体群组讨论与意图路由的托管会话

## 场景标签

`多智能体` `聊天机器人` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent management system.** Run teams of AI agents on your own infrastructure, limit what they 
> L13: EDDI (E.D.D.I, Enhanced Dialog Driven Interface) is a server you run between your users, your LLMs and your busines
> L21: - **Run.** Agents work alone or as a team, with any of 19 model providers, local models included, on your own serve
> L29: - **Open protocols.** EDDI is an MCP server (144 tools) and an MCP client, speaks A2A, and can serve deployed agent

## 星数曲线

```mermaid
xychart-beta
    title "labsai/EDDI 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 390 --> 429
    line [393, 394, 416, 421, 422, 423, 424, 425, 426, 426]
```

2026-11-25 393 → 2026-12-24 426（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b30b3aaa2b46` · [字段定义](../../DATASET.md)*
