# labsai/EDDI

⭐ 432 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/labsai/EDDI) · [官网](https://eddi.technology) · 组织维护

**自托管 AI agent 管理服务器：运行、限制、审批、审计**

EDDI 是一个部署在自己基础设施上的 AI agent 管理服务器：agent 以版本化 JSON 配置定义（模型、提示词、工具、知识、审批门），支持 19 个 LLM 提供商、多 agent 小组讨论、持久记忆与 RAG，每一步写入 HMAC 签名的审计账本。通过一个 Docker 镜像提供 REST API、Manager 管理台与聊天 UI，可作为 MCP 服务器/客户端、A2A 对等端及 OpenAI 兼容 API。Java 25/Quarkus 实现，Apache-2.0 许可。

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

- Agent 为版本化 JSON 配置，可 diff、导出 ZIP、同步实例
- 审批门支持整轮、单工具调用与小组阶段，可在 Manager/Slack/Discord/MCP 中处理
- append-only 审计账本（HMAC 签名）、GDPR/CCPA 删除导出
- MCP 服务器（149 工具）、MCP 客户端、A2A 与 OpenAI 兼容 /v1 API

## 适用场景

- 在自托管环境中集中管理带审批与预算限制的 agent 团队
- 通过 Claude/Cursor 等 MCP 客户端创建、测试和修改 agent
- 企业场景下需要审计记录与合规导出的对话系统部署
- 多渠道（Slack/Teams/Discord/邮件）统一接入 agent

## 场景标签

`多智能体` `聊天机器人` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent management system.** Run teams of AI agents on your own infrastructure, limit what they 
> L29: - **Open protocols.** EDDI is an MCP server (149 tools) and an MCP client, speaks A2A, and can serve deployed agent
> L31: EDDI is a service you deploy, not a library you import. If you want agent logic inside your own Java application, a

## 星数曲线

```mermaid
xychart-beta
    title "labsai/EDDI 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 390 --> 435
    line [393, 394, 416, 421, 422, 423, 424, 425, 426, 427, 428, 429, 431, 432, 432]
```

2026-12-04 393 → 2027-01-02 432（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7723e762c1e4` · [字段定义](../../DATASET.md)*
