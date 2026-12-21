# redouble-ai/nucleo

⭐ 19 · Java · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/redouble-ai/nucleo) · [官网](https://docs.redouble.ai) · 组织维护

**让 AI agent 运行在 Java 应用内的运行时**

面向 Java 应用的进程内 agent 运行时：agent 与业务系统运行在同一 JVM 与安全边界内，提供 Tool/Thinker/Doer 三类抽象，配合 Scope/Guardrail 代码边界与 Artifact 数据传输，由 JobDispatcher 在虚拟线程上调度数百个 agent 并做准入与限流，事件流记录每个 job、工具与模型调用。通过 Maven Central 引入，提供 Spring Boot 与 Quarkus 集成模块及 MCP 连接器；需要 Java 25 及以上 JDK。Redouble AI 另有商用平台 Silverlake 基于其构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程内运行 agent，不将业务系统交给外部运行时
- Scope/Guardrail 提供代码级边界与护栏
- JobDispatcher 基于虚拟线程的并发调度、准入与限流
- 支持 Spring Boot、Quarkus 与 MCP 服务器连接

## 适用场景

- 在既有 Java 服务中让模型在业务边界内做判断
- 让 agent 调用内部事务、权限与审计系统
- 在单个 JVM 内运行大量受配额约束的 agent
- 通过 MCP 连接器调用外部 MCP 服务器工具

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Nucleo is a runtime for AI agents that live inside your Java application: in-stack,
> L12: agents run in - it sits with them the way an application server sits with a web framework,

## 星数曲线

```mermaid
xychart-beta
    title "redouble-ai/nucleo 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-18", "2026-12-21"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-22 18 → 2026-12-21 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `022567a2414c` · [字段定义](../../DATASET.md)*
