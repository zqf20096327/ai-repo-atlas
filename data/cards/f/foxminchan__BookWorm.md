# foxminchan/BookWorm

⭐ 510 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/foxminchan/BookWorm) · [官网](https://foxminchan.github.io/BookWorm/) · 个人维护

**给架构师与 .NET 工程师的云原生微服务 + 多 Agent 参考架构**

以虚构书店业务为载体的 .NET 参考应用，用 Aspire 编排事件驱动微服务（DDD、Vertical Slice、CQRS、WolverineFx + Kafka outbox、saga、事件溯源），前端为 Bun + Turborepo 的 Next.js 多 zone 微前端，经 API 网关暴露 Storefront 与 Backoffice。AI 部分演示 Microsoft Foundry 模型与嵌入、Agent Framework 编排、MCP 工具、A2A 协议及 AG-UI/A2UI 生成式 UI，并有基于策略的 AI 治理。README 明确声明仅供演示与参考，未做生产加固；本地运行依赖 mise 与 Docker，云端部署需 Azure 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Aspire 编排的微服务参考实现：DDD/VSA、CQRS、saga、事件溯源
- 演示 MCP 工具、A2A 协议与 AG-UI/A2UI 生成式 UI 的集成
- Entra ID（PKCE、OBO）、OpenTelemetry、Pact/TUnit/Playwright 测试矩阵
- EventCatalog 架构治理与 fitness checks

## 适用场景

- 参考它搭建 .NET 微服务与事件驱动架构
- 学习多 Agent 工作流与 MCP/A2A 协议的集成方式
- 搭建带微前端和可访问性目标的现代 Web 前端

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23: BookWorm is an open-source, cloud-native bookstore reference application built with **.NET**, **Aspire**, **Domain-
> L30: - **AI and platform engineers** integrating Microsoft Foundry, MCP, A2A and AG-UI / A2UI protocols.

## 星数曲线

```mermaid
xychart-beta
    title "foxminchan/BookWorm 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-06", "2026-12-07", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 505 --> 511
    line [506, 507, 508, 509, 510, 510]
```

2026-11-29 506 → 2026-12-28 510（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `07c6e60149fc` · [字段定义](../../DATASET.md)*
