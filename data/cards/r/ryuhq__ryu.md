# ryuhq/ryu

⭐ 47 · HTML · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/ryuhq/ryu) · [官网](https://ryuhq.com) · 组织维护

**给开发者的 AI agent 部署运行平台：托管、网关与监控**

托管式 AI 部署平台：用户带上已有 agent 或 harness，平台负责云端部署运行，提供集成层连接应用、工具、模型与工作流，通过 Gateway 做路由、预算、审批与审计，并以插件与 SDK 支持扩展。部署方式包括托管云（等候名单）、桌面应用下载与自托管 Core+Gateway，自托管无需平台账号。许可分层：SDK Apache-2.0，Core/Gateway AGPL-3.0，Desktop/Island 等为源码可用许可，团队功能付费；产品处于 pre-1.0，接口可能变更。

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

- 自托管 Core 与 Gateway，无需 Ryu 账号或控制面服务
- Gateway 提供路由、预算、审批与审计控制
- 支持接入工具、MCP servers、skills、plugins 与自有模型
- 提供 Desktop、Web、CLI、移动端等多入口访问

## 适用场景

- 不自建托管设施，把已有 agent 部署到云端运行
- 对 agent 的访问范围、预算与审批做集中管控
- 通过插件与 SDK 在现成基础设施上扩展自有应用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A managed AI deployment platform: we deploy and run your AI agents in the cloud, so you don't have to maintain anyt
> L29: - **Stay in control**: routing, budgets, approvals, and audit through the Gateway.
> L78: SDK is Apache-2.0. Core and Gateway are AGPL-3.0. Desktop, Island, and shared UI packages are

## 星数曲线

```mermaid
xychart-beta
    title "ryuhq/ryu 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-18"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-02 47 → 2026-12-18 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6536152c4f7e` · [字段定义](../../DATASET.md)*
