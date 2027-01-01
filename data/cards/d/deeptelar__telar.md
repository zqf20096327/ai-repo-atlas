# deeptelar/telar

⭐ 17 · Kotlin · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/deeptelar/telar) · [官网](https://deeptelar.github.io/telar/) · 个人维护

**Kotlin 多平台的 AI agent 工作流图构建库**

以有类型小图形式组织 AI agent 与工作流的 Kotlin Multiplatform 库：每个节点是数据类上的 suspend 函数，核心引擎处理循环、并行分支、流式输出、保存点与人工审批暂停，可运行在 JVM、Android、iOS、浏览器等平台。提供 toolAgent 预置循环、图编译期错误检查、FileCheckpointer 断点续跑、OpenTelemetry 上报与 token 预算。当前为 alpha 版（0.1.0-alpha20），API 在 1.0 前可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 节点为数据类上的 suspend 函数，状态可测试、可保存、可分叉回溯
- 图错误在 compile() 阶段报告，无需运行即可发现结构问题
- 运行可暂停至文件并在重启后 resume，支持人工审批环节
- 支持 Claude、OpenAI、Gemini、Ollama 及任意 OpenAI API 兼容服务器与 MCP 工具

## 适用场景

- 用 Kotlin 构建多步骤、有分支汇合的 agent 工作流
- 流程中需要人工审批并在重启后恢复运行
- 在 Android/iOS/浏览器等多平台运行同一套 agent 逻辑

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: **AI agents and workflows for Kotlin, as small typed graphs.** You write each step as a `suspend`
> L10: every Kotlin platform, from a server to Android, iOS and the browser, and takes care of loops,
> L83:  tools of any MCP server, and `ask` returns a `@Serializable` class in place of text.

## 星数曲线

```mermaid
xychart-beta
    title "deeptelar/telar 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-18", "2027-01-01"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-03 15 → 2027-01-01 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `565da4fc75e1` · [字段定义](../../DATASET.md)*
