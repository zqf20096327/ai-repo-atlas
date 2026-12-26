# redouble-ai/nucleo

⭐ 19 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/redouble-ai/nucleo) · [官网](https://docs.redouble.ai) · 组织维护

**在 Java 应用进程内运行 AI agent 的运行时组件**

面向 Java 开发者的 agent 运行时，以 Maven Central 组件形式分发，agent 与业务系统同进程运行、不离开应用自身的安全边界。核心抽象包括 Tool（模型调用的类型化 Java 代码）、Thinker（多工具选择的 agent）、Doer（多步任务 agent）、Scope/Guardrail（任务边界与规则）、Artifact（字节级一致的数据传递）、JobDispatcher（虚拟线程上的作业调度与配额限流），并以事件流记录每次作业、工具调用与模型调用。通过 starter 集成 Spring Boot 与 Quarkus。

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

- Tool/Thinker/Doer/Scope/Guardrail 的 agent 抽象体系
- JobDispatcher 基于虚拟线程在单 JVM 运行数百 agent，含准入与限流
- 事件流记录全部作业、工具调用与模型调用（含输入输出）
- 提供 Spring Boot starter 与 Quarkus 模块集成

## 适用场景

- 在既有 Java 业务系统内运行可调用业务代码的 agent
- 让模型在代码设定的边界内对原本需人工确认的环节做判断
- 多模型盲评比较，确定任务实际所需的模型质量档位
- 并行处理一批文档的抽取任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Nucleo is a runtime for AI agents that live inside your Java application: in-stack,
> L11: Authoring frameworks give an engineer a way to write an agent. Nucleo is the layer those
> L12: agents run in - it sits with them the way an application server sits with a web framework,

## 星数曲线

```mermaid
xychart-beta
    title "redouble-ai/nucleo 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-27 18 → 2026-12-26 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `de8b58c7adab` · [字段定义](../../DATASET.md)*
