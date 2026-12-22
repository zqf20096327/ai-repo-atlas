# li4nee/Ailoom

⭐ 6 · TypeScript · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/li4nee/Ailoom) · [官网](https://li4nee.github.io/Ailoom/) · 个人维护

**自托管 AI 客服系统：知识库问答、人工接管与共享收件箱**

AiLoom 是一个自托管的 AI 客户支持平台，将知识索引检索（PostgreSQL + pgvector，无需独立向量库）生成的带引用回答嵌入网站挂件，并支持人工接管、坐席共享收件箱、路由与容量控制。工具调用限于固定目的地的只读 HTTP/MCP 操作，客户任务需经审核的受控动作流程（确认、审批、结果回读验证）。部署栈为 Docker Compose + Caddy + NestJS API + worker，处于 public beta，0.x 阶段 API 与数据库结构可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 知识库索引与检索测试，回答附来源引用与可审查 trace
- 只读工具与受控动作：固定端点、输入校验、客户确认、坐席审批、幂等与回读验证
- 人工接管与团队收件箱：坐席在线状态、容量限制、响应/解决目标
- 隐私控制支持在转录与 AI/工具请求前脱敏邮箱、电话、卡号等字段

## 适用场景

- 在自有服务器上搭建基于产品文档知识的客服机器人
- 客服团队需要 AI 与人工在同一收件箱协作与路由工单
- 让机器人执行经审核的受控客户操作（如查询订单、变更信息）
- 企业需要 MFA/OIDC/SAML 登录与 SCIM 人员同步的客服系统

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: **Self-hosted AI customer support with a shared human inbox and controlled actions.** AiLoom answers from your suppo
> L44: - **Grounded support:** index help pages, files, and text; test retrieval; inspect answer sources and traces.
> L100: The Docker Compose deployment uses Caddy, a NestJS API, a background worker, and PostgreSQL with pgvector. Postgre

## 星数曲线

```mermaid
xychart-beta
    title "li4nee/Ailoom 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-22"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-12 5 → 2026-12-22 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `141492550a1b` · [字段定义](../../DATASET.md)*
