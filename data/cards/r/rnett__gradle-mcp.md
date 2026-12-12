# rnett/gradle-mcp

⭐ 70 · Kotlin · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/rnett/gradle-mcp) · [官网](https://gradle-mcp.rnett.dev/) · 个人维护

**面向 AI agent 的 Gradle MCP 服务器：探索项目、运行任务、审计依赖**

一个 Model Context Protocol (MCP) 服务器，为 AI agent 提供操作 Gradle 项目的工具集，包括项目结构映射、后台构建运行与输出捕获、过滤测试执行及日志/堆栈读取、依赖与源码搜索、持久 Kotlin REPL、Compose UI 渲染审计，以及可索引检索的 Gradle 官方文档。内置多个 Agent Skills 引导 agent 完成 Gradle 工作流。运行需 JDK 21 或更高版本，通过 jbang 安装运行。数据格式经压缩以降低 token 上下文占用。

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

- 项目映射、任务执行、依赖审计、REPL、文档检索等 MCP 工具集
- 内置 Agent Skills 引导 agent 完成 Gradle 工作流（5 个内置技能）
- 后台运行构建并捕获指定任务输出，支持过滤测试与逐用例日志
- 紧凑数据格式以降低 token 上下文占用

## 适用场景

- 让 AI agent 检查、运行并诊断现有 Gradle 构建
- 通过 agent 修改构建定义、模块结构与依赖声明
- 让 agent 诊断涉及 variants/capabilities 的复杂依赖问题
- agent 实时执行并验证项目逻辑或可视化审计 Compose UI

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: A Model Context Protocol (MCP) server for Gradle. It gives AI agents the tools they need to explore project structur
> L15: * **Agent Skills**: Built-in workflows that guide AI agents through complex Gradle tasks.
> L72: Agent Skills are specialized guides that help AI agents navigate common Gradle workflows reliably.

## 星数曲线

```mermaid
xychart-beta
    title "rnett/gradle-mcp 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-19", "2026-11-26", "2026-12-12"]
    y-axis "stars" 67 --> 71
    line [68, 69, 70, 70]
```

2026-11-13 68 → 2026-12-12 70（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `441675bc7868` · [字段定义](../../DATASET.md)*
