# redbase-app/redb-route

⭐ 47 · C# · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/redbase-app/redb-route) · [官网](https://redbase.app) · 组织维护

**.NET 企业集成框架：以流式 DSL 连接任意系统与传输通道**

面向 .NET 开发者的 Apache Camel 风格集成框架：通过 From → Process → To 流式 DSL（或 XML 路由）连接 Kafka、RabbitMQ、Redis、SQL、HTTP、gRPC、SFTP、MQTT、S3 等传输通道，提供 40+ EIP 模式（Splitter、Saga、Circuit Breaker 等）、编译期表达式引擎、OpenTelemetry 可观测性与事务管道。路由打包为 .tpkg 模块部署到 redb.Tsak 运行时（热重载、集群、REST 管理 API）。另含 llm: 连接器（OpenAI 兼容 provider 与 Anthropic 原生 API）与 mcp: 客户端连接器，可将任意传输通道暴露为 LLM 可调用工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 外部传输 + 11 内置组件，覆盖 Kafka/RabbitMQ/MQTT/S3/gRPC/SFTP 等协议
- llm: 一级 LLM 连接器（OpenAI 兼容 14 家 API + Anthropic 原生）与 mcp: MCP 客户端连接器
- 40+ EIP 模式作为一级 DSL；编译表达式引擎（System.Linq.Expressions）
- redb.Tsak 生产运行时支持热重载、集群与 REST 管理 API

## 适用场景

- 消息代理桥接：Kafka 过滤增强后写入 RabbitMQ 或 SQL
- SFTP/文件目录轮询摄取 CSV 校验后入库并归档到 S3
- 在集成管道中把外部 MCP 工具接入 LLM agent 调用
- 跨进程重启的 Saga 补偿流程与事务性 Outbox 模式

## 场景标签

 · 领域:企业集成/中间件

## 证据(README 行号)

> L7: redb.Route is the .NET equivalent of Apache Camel — a fluent C# DSL that connects Kafka, RabbitMQ, Redis, SQL, HTTP,
> L34: - **30 external transports + 11 built-in components** (Direct, Direct-VM, VM, SEDA, Timer, Mock, Log, Bean, Control

## 星数曲线

```mermaid
xychart-beta
    title "redbase-app/redb-route 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-13", "2026-12-25", "2026-12-26"]
    y-axis "stars" 41 --> 48
    line [42, 44, 45, 46, 47, 47]
```

2026-11-27 42 → 2026-12-26 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3d38a61d2ef8` · [字段定义](../../DATASET.md)*
