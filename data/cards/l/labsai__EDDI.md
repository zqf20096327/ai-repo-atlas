# labsai/EDDI

⭐ 424 · Java · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/labsai/EDDI) · [官网](https://eddi.technology) · 组织维护

**自托管 AI agent 管理服务器：运行、限制、审批、审计**

一个部署在自有基础设施上的 AI agent 管理系统：agent 以版本化 JSON 配置定义（模型、prompt、工具、记忆、审批点），支持 19 个 LLM 提供商、RAG、持久记忆与多 agent 组讨论。核心机制为四要素——运行、限制（速率/成本预算、无 eval）、审批（人工介入 Manager/Slack/MCP）、记录（HMAC 签名的追加式审计台账，内置 GDPR/CCPA 删除导出）。单 Docker 镜像提供 REST API、管理面板与聊天 UI，Apache-2.0 许可，面向需要治理与合规的企业部署。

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

- agent 为版本化 JSON 配置，可 diff、导出 ZIP、跨实例同步
- MCP server（135 工具）/MCP client、A2A、OpenAI 兼容 /v1 API
- 审批门：整轮对话、单次工具调用或组讨论阶段等待人工
- 追加式 HMAC 签名审计台账与 GDPR/CCPA 删除导出

## 适用场景

- 在企业自有服务器上运行受治理的 AI agent 团队
- 为关键决策设置人工审批并保留可审计的操作记录
- 通过 Claude/Cursor 等 MCP 客户端构建和管理 agent
- 满足 GDPR/CCPA 合规要求的对话系统部署

## 场景标签

`多智能体` `聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent management system.** Run teams of AI agents on your own infrastructure, limit what they 
> L29: - **Open protocols.** EDDI is an MCP server (135 tools) and an MCP client, speaks A2A, and can serve deployed agent

## 星数曲线

```mermaid
xychart-beta
    title "labsai/EDDI 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 390 --> 426
    line [394, 393, 394, 416, 421, 422, 423]
```

2026-11-18 394 → 2026-12-17 423（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `fdc7b4577f02` · [字段定义](../../DATASET.md)*
