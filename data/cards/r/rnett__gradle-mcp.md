# rnett/gradle-mcp

⭐ 71 · Kotlin · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/rnett/gradle-mcp) · [官网](https://gradle-mcp.rnett.dev/) · 个人维护

**给 AI agent 提供 Gradle 工具的 MCP 服务器**

面向 AI agent 的 Gradle MCP 服务器，提供项目结构探索、后台构建任务执行与监控、过滤测试套件运行并读取完整日志、依赖与源码搜索、持久 Kotlin REPL、Compose UI 渲染为图像、Gradle 文档检索及 Develocity 构建扫描发布等工具。数据格式针对低上下文占用设计。通过 JBang 运行，需 JDK 21 及以上；内置 5 个 Agent Skills 工作流指引 agent 完成 Gradle 任务，Claude Code 与 opencode 可直接从服务器加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 项目映射、后台构建、测试日志与依赖审计等 MCP 工具集
- 内置 5 个 Agent Skills 指引 agent 完成 Gradle 工作流
- 持久 Kotlin REPL 与 Compose UI 渲染为图像
- 紧凑数据格式以降低上下文占用

## 适用场景

- 让 AI agent 探索和诊断 Gradle 多模块项目
- 通过 agent 运行过滤测试并获取堆栈日志
- 在 agent 会话中审计依赖并检索 Gradle 文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: A Model Context Protocol (MCP) server for Gradle. It gives AI agents the tools they need to explore project structur
> L33: > JDK 21 or higher is required to run `gradle-mcp`.

## 星数曲线

```mermaid
xychart-beta
    title "rnett/gradle-mcp 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-23", "2026-12-25"]
    y-axis "stars" 69 --> 72
    line [70, 71, 71]
```

2026-11-26 70 → 2026-12-25 71（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `19772cbd7169` · [字段定义](../../DATASET.md)*
