# labsai/EDDI

⭐ 426 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/labsai/EDDI) · [官网](https://eddi.technology) · 组织维护

**自托管 AI agent 管理服务器：限制权限、人工审批与全程审计**

EDDI 是部署在自己基础设施上的 agent 管理服务器：agent 以版本化 JSON 配置定义（模型、提示词、工具、知识、审批点），通过 REST API、管理面板与聊天 UI 由单一 Docker 镜像提供服务。核心机制包括 19 个模型提供方接入、工具白名单与成本预算、按回合/工具调用/群组阶段的人工审批门、HMAC 签名的追加式审计账本，以及 GDPR/CCPA 删除导出。提供 MCP server/client、A2A 与 OpenAI 兼容 API。运行需 Docker，开发需 JDK 25。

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

- agent 即配置：模型/提示词/工具为版本化 JSON，可 diff、导出 ZIP、跨实例同步
- 人工审批门覆盖整回合、单次工具调用与群组讨论阶段，可从 Manager/Slack/MCP 处理
- 追加式审计账本（HMAC 签名）与 GDPR/CCPA 删除导出内置
- MCP server（141 工具）与 MCP client、A2A、OpenAI 兼容 /v1 API

## 适用场景

- 企业内自托管运行 agent 并对高风险操作设置人工审批
- 让已有的 Claude/Cursor 等 MCP 助手代为创建和运维 agent
- 需要逐步骤审计记录与合规删除导出的对话系统部署

## 场景标签

`Agent 框架` `多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent management system.** Run teams of AI agents on your own infrastructure, limit what they 
> L13: EDDI (E.D.D.I, Enhanced Dialog Driven Interface) is a server you run between your users, your LLMs and your busines
> L21: - **Run.** Agents work alone or as a team, with any of 19 model providers, local models included, on your own serve

## 星数曲线

```mermaid
xychart-beta
    title "labsai/EDDI 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 390 --> 429
    line [393, 394, 416, 421, 422, 423, 424, 425, 426, 426]
```

2026-11-24 393 → 2026-12-23 426（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fae97aad1ed0` · [字段定义](../../DATASET.md)*
