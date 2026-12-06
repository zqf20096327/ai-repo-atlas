# tachyonmcp/tachyon

⭐ 41 · Java · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/tachyonmcp/tachyon) · [官网](https://tachyonmcp.dev) · 组织维护

**面向 Java/Kotlin 开发者的 MCP 服务器运行时**

Tachyon MCP 是 Java 21+ 的 Model Context Protocol 服务器运行时，实现 MCP 2025-11-25 与 2026-07-28 两个版本并通过官方一致性测试。支持同步 Java 处理器与协程优先的 Kotlin DSL，阻塞处理器运行在虚拟线程上，不依赖应用框架。默认无状态，可选可恢复会话（SSE 重放、TTL 清理）；传输层基于 Netty，自动检测 io_uring/epoll/kqueue 原生传输。提供工具、任务、资源、提示、补全、技能等 MCP 能力，内置 OpenTelemetry 观测集成，通过 Maven Central 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 MCP 2025-11-25 与 2026-07-28，通过官方一致性套件
- 同步 Java 处理器或协程优先 Kotlin DSL，阻塞代码运行于虚拟线程
- Netty 传输、可恢复会话、Last-Event-ID 重放
- 适配 mcp-java/LangChain4j/Spring AI 注解服务，内置 OpenTelemetry

## 适用场景

- 为 LLM 应用构建 Java/Kotlin 的 MCP 服务器
- 将现有 Spring AI/LangChain4j 注解服务迁移到 MCP
- 需要可恢复会话与可观测性的生产环境 MCP 部署

## 场景标签

 · 领域:LLM 基础设施/MCP

## 证据(README 行号)

> L18: **Tachyon MCP** is a Java 21+ server runtime for the
> L22: Build servers with synchronous Java handlers or a coroutine-first Kotlin DSL. Tachyon runs

## 星数曲线

```mermaid
xychart-beta
    title "tachyonmcp/tachyon 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-23", "2026-11-30", "2026-12-06"]
    y-axis "stars" 36 --> 42
    line [37, 38, 39, 40, 41, 41]
```

2026-11-06 37 → 2026-12-06 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a09c1b703376` · [字段定义](../../DATASET.md)*
