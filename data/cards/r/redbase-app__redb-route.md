# redbase-app/redb-route

⭐ 46 · C# · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/redbase-app/redb-route) · [官网](https://redbase.app) · 组织维护

**给 .NET 开发者的企业集成框架：用 C# DSL 连接任意系统**

面向 .NET 的企业集成框架，定位为 Apache Camel 风格实现：通过 Fluent C# DSL 或 XML 以 From → Process → To 管道连接 30 多种外部传输（Kafka、RabbitMQ、MQTT、S3、gRPC、SFTP、SQL 等）与 11 种内置组件，提供 30+ EIP 模式、编译期表达式引擎、事务路由与内置 OpenTelemetry。附带 llm: 连接器（OpenAI 兼容 14 家 API、Anthropic 原生 API）、mcp: MCP 客户端连接器与 .AsLlmTool()。生产部署需配合运行时容器 redb.Tsak。NuGet 分发，Apache 2.0。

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

- 30+ 传输与 53 个组件，URI scheme 驱动的任意协议桥接
- 30+ EIP 模式（Splitter、Saga、Circuit Breaker、Scatter-Gather 等）
- llm: 连接器与 mcp: MCP 客户端，可将任意传输暴露为 LLM 可调用工具
- 通过 System.Linq.Expressions 编译表达式，委托缓存无解释器开销

## 适用场景

- 在一条管道里桥接 Kafka、SQL、SFTP、HTTP 等多协议消息流
- 搭建文件摄取管道（SFTP 轮询→CSV 解析→SQL 入库→归档 S3）
- 为事件驱动微服务编写路由并全程获得 OpenTelemetry 追踪
- 让 LLM agent 通过 AsLlmTool/MCP 调用现有系统传输通道

## 场景标签

 · 领域:企业系统集成/中间件

## 证据(README 行号)

> L7: redb.Route is the .NET equivalent of Apache Camel — a fluent C# DSL that connects Kafka, RabbitMQ, Redis, SQL, HTTP,
> L34: - **30 external transports + 11 built-in components** (Direct, Direct-VM, VM, SEDA, Timer, Mock, Log, Bean, Control
> L35: - **MCP client connector — `mcp:` URI.** `redb.Route.Llm.Mcp` spawns external **Model Context Protocol** servers (s

## 星数曲线

```mermaid
xychart-beta
    title "redbase-app/redb-route 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-13", "2026-12-16"]
    y-axis "stars" 40 --> 47
    line [41, 42, 44, 45, 46, 46]
```

2026-11-17 41 → 2026-12-16 46（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a90b9f7177d2` · [字段定义](../../DATASET.md)*
