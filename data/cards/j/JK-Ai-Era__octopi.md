# JK-Ai-Era/octopi

⭐ 131 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/JK-Ai-Era/octopi) · [官网](https://octopi-agent.com/en/) · 个人维护 · 中文 README

**构建 AI 应用的 Agent 引擎：运行时、记忆与治理一体**

Octopi 是一个 agent 引擎组件，供开发者在之上构建 AI 产品，而非独立应用或编排 DSL。引擎负责会话持续性、SQLite 存储的记忆/认知/智慧基底、可检查的上下文管线、工具权限约束（effectPolicy）与运行监督；宿主应用保留身份边界（Principal/Intent/IAM）。Agent 以 Markdown 文件目录定义，可通过 CLI 向导初始化、TUI 聊天、headless 单次运行（带退出码契约）或 TypeScript 库嵌入；支持内置工具、宿主注册工具与 MCP 服务器接入。需要 Node.js ≥ 24。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话持续性、记忆基底、治理与监督作为引擎内置运行时
- Agent 以 Markdown 目录定义，人格与技能可 diff/版本化
- octopi run 提供 headless 单次运行，退出码映射结果类别
- 支持内置工具、agent.registerTool 与 MCP SDK 客户端三种工具来源

## 适用场景

- 在产品中嵌入带持久记忆与权限约束的 agent 运行时
- 用 CI 脚本以 headless 方式执行 agent 任务并按退出码判断结果
- 为组织或多组织部署搭建共享知识库的 agent 服务

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L34: Octopi is an **agent engine** — a component you build AI-powered
> L40: - **The engine keeps the runtime.** Session, Run, memory, context, tools,

## 星数曲线

```mermaid
xychart-beta
    title "JK-Ai-Era/octopi 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-25"]
    y-axis "stars" 94 --> 138
    line [97, 107, 116, 124, 133, 134, 135, 133, 131, 131]
```

2026-11-28 97 → 2026-12-25 131（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3e348e44ea1b` · [字段定义](../../DATASET.md)*
