# labsai/EDDI

⭐ 425 · Java · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/labsai/EDDI) · [官网](https://eddi.technology) · 组织维护

**自托管 AI 代理管理系统：限权、审批、审计每一步**

EDDI 是一个部署在自有服务器上的 AI 代理管理服务（非库）：代理以版本化 JSON 配置定义模型、提示词、工具与知识库，支持 19 个模型供应商与本地模型、多代理群组讨论、持久记忆、RAG（8 嵌入供应商/6 向量库）、人工审批门与 HMAC 签名的追加式审计账本，内置 GDPR/CCPA 删除导出。以单个 Docker 镜像提供 REST API、管理面板与聊天 UI，可跑在 Docker Compose/Kubernetes/OpenShift，基于 MongoDB 或 PostgreSQL。Apache-2.0，另提供商业支持。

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

- 代理即版本化 JSON 配置，可 diff、导出 ZIP、跨实例同步
- 工具白名单、速率与成本预算限制，无 eval/脚本引擎
- 审批门（整轮/单工具调用/群组阶段）与 HMAC 签名审计账本
- MCP server（136 工具）/MCP client、A2A、OpenAI 兼容 API

## 适用场景

- 在企业自有基础设施上托管并管控 AI 代理团队
- 代理执行关键操作前插入人工审批流程
- 对接 Slack/IDE 助手让已有 assistant 治理化地调用内部 API 与知识库
- 需要合规审计记录的行业部署（HIPAA/EU AI Act 指南）

## 场景标签

`多智能体` `聊天机器人` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent management system.** Run teams of AI agents on your own infrastructure, limit what they 
> L29: - **Open protocols.** EDDI is an MCP server (136 tools) and an MCP client, speaks A2A, and can serve deployed agent
> L31: EDDI is a service you deploy, not a library you import. If you want agent logic inside your own Java application, a

## 星数曲线

```mermaid
xychart-beta
    title "labsai/EDDI 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 390 --> 428
    line [393, 394, 416, 421, 422, 423, 424, 425, 425]
```

2026-11-22 393 → 2026-12-21 425（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bff0c79b6417` · [字段定义](../../DATASET.md)*
