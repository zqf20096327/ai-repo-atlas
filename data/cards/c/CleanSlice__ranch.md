# CleanSlice/ranch

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/CleanSlice/ranch) · [官网](https://ranch.cleanslice.org) · 组织维护

**在自有 Kubernetes 上部署并管控产品 AI agent 的自托管平台**

将 agent 以 pod 形式运行在 Kubernetes 上：用模板描述 agent、按需启动多个实例，从同一控制台对话与查看其步骤与来源。管理面板管理 LLM key、技能、MCP 服务器、知识库、评测与用量计费；支持 A2A 代理委托、script 标签嵌入网站、Telegram bot 与 HTTP 端点接入。API 基于 NestJS/Prisma 与 PostgreSQL，用 Argo Workflows 启动 pod，文件与密钥存于 S3 兼容存储；知识栈包含 Ollama 与 LightRAG。面向想把 agent 放进自己产品、自有服务器与密钥的产品团队、运维与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 以 Kubernetes pod 运行，可启停、设 CPU/内存配额并查看实时状态
- A2A 协议让 agent 之间委托提问，聊天中展示被询问的 peer 及原因
- 面向产品的接入方式：script 标签、Telegram bot、HTTP 同步端点与分享链接
- 内置 Rancher agent，通过对话为其创建其他 agent

## 适用场景

- 在自有服务器上为产品接入客服或问答 agent
- 运维统一查看每个 agent 的行为、用量与成本
- 通过 HTTP API 或嵌入式聊天组件把 agent 集成到自有站点

## 场景标签

`聊天机器人` `RAG` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L7: Ranch runs AI agents as pods on Kubernetes. You describe an agent once as a template, start as many as you need, and
> L35: - **Agents as pods.** Start, stop and restart them, set CPU and memory per agent, watch their status live.
> L37: - **An admin panel for operators.** LLM keys, skills, MCP servers, knowledge bases, evaluations, usage and cost per

## 星数曲线

```mermaid
xychart-beta
    title "CleanSlice/ranch 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-21 16 → 2026-12-25 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9af949680bf6` · [字段定义](../../DATASET.md)*
