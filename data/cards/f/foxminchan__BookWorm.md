# foxminchan/BookWorm

⭐ 506 · C# · MIT · 推送 2026-12-04 · [GitHub](https://github.com/foxminchan/BookWorm) · [官网](https://foxminchan.github.io/BookWorm/) · 个人维护

**开发者参考架构：用 .NET Aspire 构建多代理微服务应用**

以 .NET Aspire 为基础的云原生示例项目，展示 DDD 与垂直切片架构、CQRS、gRPC 服务通信、saga/事件溯源/outbox 等微服务模式，前端为 Next.js 微前端。AI 部分集成 Microsoft Foundry 的 LLM 与嵌入，使用 Agent Framework 编排多代理工作流，并通过 MCP、A2A、AG-UI、A2UI 协议实现工具调用、代理间通信与代理生成 UI。README 明确声明仅供演示，非生产就绪；本地运行依赖 mise 与 Docker，云端部署需 Azure 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 .NET Aspire 的微服务与微前端参考架构
- Agent Framework 多代理编排，集成 MCP/A2A/AG-UI/A2UI 协议
- DDD+CQRS+saga+事件溯源等微服务模式演示
- Next.js 多区域微前端店面与后台

## 适用场景

- 参考该架构搭建 .NET 云原生多代理应用
- 学习 DDD、CQRS、事件溯源等模式在微服务中的落地
- 了解 MCP/A2A 等代理协议的实际集成方式

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23:  ⭐ BookWorm showcases Aspire in a cloud-native application with AI integration. Built with DDD and VSA, it features
> L45: - [x] Incorporated AI components:
> L47:  - [x] Orchestrated multi-agent workflows using Agent Framework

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0d1a1bc1fa88` · [字段定义](../../DATASET.md)*
