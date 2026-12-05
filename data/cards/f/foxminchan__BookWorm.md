# foxminchan/BookWorm

⭐ 506 · C# · MIT · 推送 2026-12-04 · [GitHub](https://github.com/foxminchan/BookWorm) · [官网](https://foxminchan.github.io/BookWorm/) · 个人维护

**基于 Aspire 微服务构建多智能体应用的参考架构**

以 .NET Aspire 微服务为骨架的示例项目（README 声明仅供演示、非生产就绪），采用 DDD 与 Vertical Slice 架构、CQRS、gRPC 服务通信，并演示 outbox/inbox、saga、事件溯源等微服务模式。AI 部分：通过 Microsoft Foundry 使用 LLM 与 embeddings，用 Agent Framework 编排多智能体工作流，以 MCP 标准化工具接入，支持 A2A、AG-UI 与 A2UI 协议及基于策略的智能体治理。前端为 Next.js 微前端（storefront 与 backoffice），本地运行依赖 mise 与 Docker，可部署到 Azure。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent Framework 编排多智能体工作流，MCP 标准化 AI 工具接入
- 支持 A2A 智能体通信、AG-UI 交互与 A2UI 富 UI 生成协议
- DDD+VSA+CQRS 与 outbox/inbox、saga、事件溯源等微服务模式
- Azure 部署流程（az login/aspire deploy）与 GitHub Actions CI/CD

## 适用场景

- 学习如何在 Aspire 微服务中编排多智能体工作流
- 参考 MCP/A2A/AG-UI 协议在 .NET 项目中的集成方式
- 搭建带 storefront 与 backoffice 的微前端单体仓库项目

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23:  ⭐ BookWorm showcases Aspire in a cloud-native application with AI integration. Built with DDD and VSA, it features
> L47:  - [x] Orchestrated multi-agent workflows using Agent Framework
> L48:  - [x] Standardized AI tooling with Model Context Protocol (MCP)

## 星数曲线

```mermaid
xychart-beta
    title "foxminchan/BookWorm 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-16", "2026-11-21", "2026-12-05"]
    y-axis "stars" 505 --> 509
    line [508, 507, 508, 507, 508, 506, 506]
```

2026-11-02 508 → 2026-12-05 506（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ffdc965a261f` · [字段定义](../../DATASET.md)*
