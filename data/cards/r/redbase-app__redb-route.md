# redbase-app/redb-route

⭐ 45 · C# · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/redbase-app/redb-route) · [官网](https://redbase.app) · 组织维护

**.NET 企业集成框架：用 C# DSL 在系统间路由与转换消息**

面向 .NET 开发者的企业集成框架，提供 fluent C# DSL，以 From→Process→To 管道连接 Kafka、RabbitMQ、MQTT、S3、gRPC、SFTP、SQL 等 29 种外部传输与 5 种内置组件，实现 30 余种 EIP 模式（Splitter、Aggregator、Saga、Circuit Breaker 等）。表达式引擎在构建期编译为委托，内置 OpenTelemetry 与事务路由。生产部署需搭配 redb.Tsak 运行时容器。其 eDelivery AS4 4.6.1 版本通过欧盟委员会一致性测试。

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

- 29 种外部传输加 5 种内置组件，统一 URI 端点接入
- 30+ EIP 模式作为一等 DSL 构建器
- llm: 连接器支持 OpenAI 兼容 API 与 Anthropic Messages API，.AsLlmTool() 可将其他传输暴露为 LLM 工具
- mcp: 连接器可启动外部 MCP 服务器并注册其工具

## 适用场景

- 在 Kafka 与 RabbitMQ 等消息系统之间做桥接与转换
- 搭建 SFTP 文件轮询到 SQL 入库的数据摄取管道
- 用 DSL 实现带补偿步骤的 Saga 流程编排
- 把 HTTP webhook 校验后分发到内部队列

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: redb.Route is the .NET equivalent of Apache Camel — a fluent C# DSL that connects Kafka, RabbitMQ, Redis, SQL, HTTP,
> L34: - **29 external transports + 5 built-in components** (Direct, SEDA, Timer, Mock, Log). One of them — `llm:` — is a 
> L35: - **MCP client connector — `mcp:` URI.** `redb.Route.Llm.Mcp` spawns external **Model Context Protocol** servers (s

## 星数曲线

```mermaid
xychart-beta
    title "redbase-app/redb-route 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 40 --> 46
    line [41, 42, 44, 45, 45]
```

2026-11-02 41 → 2026-12-05 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ccc4cfa859b5` · [字段定义](../../DATASET.md)*
