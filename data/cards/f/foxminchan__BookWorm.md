# foxminchan/BookWorm

⭐ 509 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/foxminchan/BookWorm) · [官网](https://foxminchan.github.io/BookWorm/) · 个人维护

**.NET/Aspire 微服务书店参考架构，演示多智能体集成**

基于 .NET、Aspire、领域驱动设计与垂直切片架构的开源云原生书店参考应用，前端采用 Next.js 微前端（Bun + Turborepo monorepo）。后端为事件驱动微服务：CQRS、gRPC、WolverineFx + Kafka outbox/inbox、saga、事件溯源、API 网关等。AI 部分集成 Microsoft Foundry 的 LLM 与嵌入、Agent Framework 编排，以及 MCP、A2A、AG-UI/A2UI 协议。面向架构师与前后端、AI 平台工程师作演示参考，README 明确声明未为生产环境加固。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Aspire 编排的 DDD/垂直切片微服务参考实现（CQRS、saga、事件溯源）
- 集成 MCP、A2A、AG-UI/A2UI 协议与 Agent Framework 多智能体工作流
- Next.js 多 zone 微前端（Storefront/Commerce/Backoffice），WCAG 2.1 AA 目标
- 提供 mise 任务、本地 Docker 运行与 Azure 部署流程

## 适用场景

- 学习 .NET 微服务与事件驱动架构的组织方式
- 参考如何在应用中集成多智能体与 MCP/A2A 协议
- 作为微前端 monorepo 与可观测性实践的示例工程

## 场景标签

`多智能体` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L23: BookWorm is an open-source, cloud-native bookstore reference application built with **.NET**, **Aspire**, **Domain-
> L44: |**AI & Agent Protocols**|Microsoft Foundry LLMs and embeddings, Agent Framework orchestration, MCP tooling, A2A pr
> L19: > This project is for demonstration and reference purposes only and is not hardened for production use.

## 星数曲线

```mermaid
xychart-beta
    title "foxminchan/BookWorm 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 505 --> 511
    line [506, 507, 508, 509, 510, 509, 509]
```

2026-12-04 506 → 2027-01-02 509（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `4c4d116c59fa` · [字段定义](../../DATASET.md)*
