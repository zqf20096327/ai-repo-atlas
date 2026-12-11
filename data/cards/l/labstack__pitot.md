# labstack/pitot

⭐ 173 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/labstack/pitot) · [官网](https://pitot.dev) · 组织维护

**单二进制可观测平台：接收 OTLP、存 Parquet、用 DuckDB 查询**

用 Go 编写的单二进制可观测性平台：通过 gRPC 和 HTTP 接收 OpenTelemetry 的 traces、logs、metrics，本地存储为 Parquet，以 DuckDB 做分析查询，提供内置查询语言 PitotQL、仪表盘与错误率/延迟告警。内置自然语言调查 agent，并暴露 MCP 服务器供外部 agent 使用。运行时不依赖外部存储服务，但为单节点设计，无集群与复制。预发布阶段，接口变更不保证迁移路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单进程集成 OTLP 接收、Parquet 存储、DuckDB 查询、告警与 Web 客户端
- 内置调查 agent 与 MCP 服务器，共享同一套类型化查询工具
- 无 AI provider 时 PitotQL 查询、仪表盘等功能仍可运行
- 基准测试在 8 vCPU/32GB 机器上每秒接收 507,311 条遥测项

## 适用场景

- 为微服务收集 traces、logs、metrics 并排查事故
- 让 AI agent 通过 MCP 查询和调查遥测数据
- 在单机自托管场景替代多组件存储栈

## 场景标签

 · 领域:可观测性/监控

## 证据(README 行号)

> L27: - Explore and PitotQL for querying telemetry without an AI provider.
> L97: requires its key at startup. With no provider, chat is disabled and the other features still work.
> L29: - An MCP server for external agents using the same typed query tools.

## 星数曲线

```mermaid
xychart-beta
    title "labstack/pitot 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 96 --> 180
    line [103, 117, 127, 131, 137, 146, 152, 155, 158, 160, 162, 163, 164, 165, 166, 168, 170, 171, 173, 173]
```

2026-11-12 103 → 2026-12-11 173（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d216060e0e8e` · [字段定义](../../DATASET.md)*
