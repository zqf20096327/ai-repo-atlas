# labsai/EDDI

⭐ 421 · Java · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/labsai/EDDI) · [官网](https://eddi.technology) · 组织维护

**自托管 AI agent 管理服务器：运行、限制、审批、审计**

EDDI 是部署在自有基础设施上的 AI agent 管理系统，agent 以版本化 JSON 配置定义模型、提示词、工具与审批门槛。核心机制包括四类治理：运行（19 个模型供应商、多 agent 群组协作）、限制（速率与成本预算、密钥加密保管库、禁止任意代码执行）、审批（按轮次/工具调用/群组阶段的 human-in-the-loop 门槛）、审计（HMAC 签名的 append-only 台账，内置 GDPR/CCPA 删除导出）。单 Docker 镜像提供 REST API、管理面板与聊天 UI，支持 Kubernetes/OpenShift 部署，Apache-2.0 许可。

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

- agent 即配置：模型、提示词、工具、知识库均为可 diff/导出/同步的版本化 JSON
- MCP server（133 工具）与 MCP client、A2A、OpenAI 兼容 API 等开放协议
- human-in-the-loop 审批门槛，可在 Manager、Slack 或 MCP 中处理
- append-only 审计台账（HMAC 签名）与 GDPR/CCPA 删除导出

## 适用场景

- 在企业自有服务器上托管带审批与审计的 AI agent 团队
- 让现有助手（Claude/Cursor 等）通过 MCP 管理和调用可访问内部系统的 agent
- 多 agent 群组讨论、投票与人类成员参与的协作场景
- 有合规留痕要求的 agent 部署（HIPAA/EU AI Act 部署指南）

## 场景标签

`多智能体` `Agent 框架` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent management system.** Run teams of AI agents on your own infrastructure, limit what they 
> L29: - **Open protocols.** EDDI is an MCP server (133 tools) and an MCP client, speaks A2A, and can serve deployed agent
> L31: EDDI is a service you deploy, not a library you import. If you want agent logic inside your own Java application, a

## 星数曲线

```mermaid
xychart-beta
    title "labsai/EDDI 星数(近 7 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-19", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 391 --> 423
    line [393, 394, 393, 394, 416, 421, 421]
```

2026-11-14 393 → 2026-12-13 421（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ff51865467a1` · [字段定义](../../DATASET.md)*
