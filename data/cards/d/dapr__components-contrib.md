# dapr/components-contrib

⭐ 607 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dapr/components-contrib) · [官网](https://docs.dapr.io/reference/components-reference/) · 组织维护

**为 Dapr 提供可插拔分布式组件的社区库**

面向构建分布式应用的社区驱动组件仓库，为 Dapr 提供可复用的绑定、发布订阅、状态存储、密钥管理、名称解析、配置存储、中间件、工作流等组件实现，覆盖 AWS、Azure、GCP 及开源后端（如 Kafka、RabbitMQ、CosmosDB）。组件与 Dapr 项目分离解耦，开发者无需关心底层实现即可交互使用。README 未给出本仓库的安装命令，指引到 Dapr 文档了解组件使用方式，并包含贡献指南与社区行为准则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 8 类可插拔组件：绑定、发布订阅、状态存储、密钥存储、名称解析、配置存储、中间件、工作流
- 覆盖 AWS、Azure、GCP 及开源后端
- 与 Dapr 项目分离解耦，可独立复用

## 适用场景

- 为 Dapr 应用接入 Kafka、RabbitMQ 等消息系统
- 为分布式应用统一管理状态存储与密钥
- 为 Dapr 侧车替换或扩展组件后端实现

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: The purpose of Components Contrib is to provide open, community-driven, reusable components for building distributed
> L13: Available component types:

## 星数曲线

```mermaid
xychart-beta
    title "dapr/components-contrib 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 604 --> 608
    line [605, 606, 607, 607]
```

2026-12-18 605 → 2027-01-01 607（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `9fa0c1c8279a` · [字段定义](../../DATASET.md)*
