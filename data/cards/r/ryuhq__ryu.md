# ryuhq/ryu

⭐ 47 · HTML · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/ryuhq/ryu) · [官网](https://ryuhq.com) · 组织维护

**给开发者的 agent 部署运行平台：托管、监控与权限控制**

一个 AI agent 基础设施平台，解决 agent 上线后的托管、权限、密钥、集成、监控与成本管理问题。用户自带已有的 agent 或 harness（如 Claude Code、Codex），接入所需模型与工具；通过 Gateway 控制路由、预算、审批与审计，通过插件、SDK、MCP servers 扩展能力。支持本地机器、自有服务器自托管（Core+Gateway），或使用 Ryu Cloud 托管部署；提供 Desktop、Web、CLI、mobile 等多种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自带 agent 与模型（bring your own agent），支持 Claude Code、Codex、OpenClaw 等 harness
- Gateway 提供路由、预算、审批与审计控制
- 接入工具、MCP servers、skills 与插件生态
- 自托管无需 Ryu 账号或控制面服务

## 适用场景

- 把已开发好的 agent 部署到生产环境而无需自建托管设施
- 对 agent 的工具访问权限、预算与审批做集中管控
- 在不锁定单一模型服务商的前提下运行多个 agent harness

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: models it needs, and Ryu keeps it running. An integration layer connects your apps, tools, models,
> L29: - **Stay in control**: routing, budgets, approvals, and audit through the Gateway.
> L36: download the desktop app. To self-host instead, install Core and

## 星数曲线

```mermaid
xychart-beta
    title "ryuhq/ryu 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-12"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-02 47 → 2026-12-12 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0200ed37709e` · [字段定义](../../DATASET.md)*
