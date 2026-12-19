# redbase-app/redb-route

⭐ 46 · C# · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/redbase-app/redb-route) · [官网](https://redbase.app) · 组织维护

**.NET 企业集成框架：用 C# DSL 连接 30+ 传输与 40+ EIP 模式**

面向 .NET 开发者的企业集成框架，定位为 .NET 环境下的 Apache Camel 等价物：通过 From → Process → To 管道连接 Kafka、RabbitMQ、Redis、SQL、HTTP、gRPC、SFTP、MQTT、S3 等传输端点，提供 40+ EIP 模式（Splitter、Saga、Circuit Breaker 等）、编译型表达式引擎、事务路由与内置 OpenTelemetry。其中 llm: 是一级 LLM 传输组件（OpenAI 兼容 14 家 API 与 Anthropic 原生 API），mcp: 连接器可加载外部 MCP 服务器工具，.AsLlmTool() 可将其他传输暴露为 LLM 工具。生产部署以 .tpkg 模块运行于 redb.Tsak 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个外部传输 + 11 个内置组件，共 53 组件 57 URI 方案
- llm: 一级 LLM 连接器与 mcp: 客户端连接器，任意传输可经 .AsLlmTool() 成为 LLM 工具
- 40+ EIP 模式与编译到 Func<IExchange,T> 的表达式引擎
- eDelivery AS4 v1.16 符合性测试 76/76 通过（4.6.1 版证书）

## 适用场景

- 在一条管道里桥接 Kafka、RabbitMQ、MQTT、SQL 等不同协议的系统
- SFTP 文件轮询 → CSV 解析 → SQL 写入 → S3 归档的数据摄取管道
- 用 .Saga() 做带补偿步骤的流程编排
- 把 Stripe/GitHub webhook 校验后扇出到内部队列

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: redb.Route is the .NET equivalent of Apache Camel — a fluent C# DSL that connects Kafka, RabbitMQ, Redis, SQL, HTTP,
> L34: - **30 external transports + 11 built-in components** (Direct, Direct-VM, VM, SEDA, Timer, Mock, Log, Bean, Control
> L35: - **MCP client connector — `mcp:` URI.** `redb.Route.Llm.Mcp` spawns external **Model Context Protocol** servers (s

## 星数曲线

```mermaid
xychart-beta
    title "redbase-app/redb-route 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-13", "2026-12-19"]
    y-axis "stars" 40 --> 47
    line [41, 42, 44, 45, 46, 46]
```

2026-11-20 41 → 2026-12-19 46（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d701beac6df1` · [字段定义](../../DATASET.md)*
