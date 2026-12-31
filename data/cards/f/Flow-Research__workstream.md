# Flow-Research/workstream

⭐ 16 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/Flow-Research/workstream) · 组织维护

**给人类与 AI Agent 协作贡献提供规则校验与记录的协议+后端**

Workstream 提供一套治理化贡献的生命周期协议与实现软件：项目定义锁定规则，贡献者（人类或 AI Agent）领取任务并提交 ZIP 包，经 PRE/POST 确定性检查、策略化人工或自动验收后，写入不可篡改的 ContributionRecord 与条件奖励记录，并由 Finance 模块完成 NGN 银行账户、批量支付与 Paystack 打款。v0.1 提供 FastAPI 后端、Celery worker、Smol microVM 隔离检查器运行时、Go CLI（164 命令）与 MCP Server（164 工具）；Web 前端明确推迟到 v0.1 之后，独立规范与一致性套件仍属未来工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PRE/POST 确定性检查 + 隔离 Smol microVM 检查器运行时
- 不可篡改 ContributionRecord 与全程历史保留
- MCP Server 暴露 164 个工具，Go CLI 含 164 条命令
- Finance 模块支持 Paystack 转账与 OTP/webhook 对账

## 适用场景

- 组织需要治理人类与 AI Agent 混合提交的任务成果
- 为已验收贡献记录证据并驱动补偿支付流程
- 通过 MCP 让 Agent 直接接入任务领取、提交与审查流程

## 场景标签

 · 领域:AI Agent 工作流治理/基础设施

## 证据(README 行号)

> L4: enforces it for humans, AI agents, or both. It turns project-defined tasks,
> L20: - **The software that applies those rules.** This repository contains the
> L98: |**MCP Server (`mcp_server/`)**|Authenticated Model Context Protocol adapter exposing `164` tools across `17` modul

## 星数曲线

```mermaid
xychart-beta
    title "Flow-Research/workstream 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-31"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-02 15 → 2026-12-31 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `11c87a589083` · [字段定义](../../DATASET.md)*
