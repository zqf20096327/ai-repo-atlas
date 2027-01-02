# JK-Ai-Era/octopi

⭐ 131 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/JK-Ai-Era/octopi) · [官网](https://octopi-agent.com/en/) · 组织维护 · 中文 README

**面向构建 AI 应用的开发者的 Agent 运行引擎**

Octopi 是一个 agent 引擎组件，用于在其上构建 AI 产品，不是独立应用或编排 DSL。引擎负责运行时：会话连续性、基于 SQLite 的记忆基底（Memory/Cognition/Wisdom）、可检视的上下文管道、治理与监督；宿主应用保留 IAM 与身份边界。Agent 以 Markdown 文件目录定义，工具来自内置、宿主注册与 MCP 服务器。提供 CLI（init 向导、serve、chat、run、doctor）、Web 控制台与 TypeScript 库两条使用路径，支持个人/组织/多组织部署模式。需 Node.js ≥ 24。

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

- 会话连续性作为一等聚合，JSONL 持久化
- SQLite 记忆基底与逐 token 可检视的上下文管道
- 引擎内置治理与监督，含预算与行为异常区分
- CLI/Web 双向导，支持 headless 单次运行并返回结构化退出码

## 适用场景

- 在自有产品中嵌入带持久会话与记忆的 agent 运行时
- 在 CI 或脚本中以 headless 方式运行单次 agent 任务
- 搭建个人或组织级、多组织隔离的 agent 部署

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L34: Octopi is an **agent engine** — a component you build AI-powered
> L40: - **The engine keeps the runtime.** Session, Run, memory, context, tools,
> L219: Tools arrive from three places: built-in harness tools, host-registered tools

## 星数曲线

```mermaid
xychart-beta
    title "JK-Ai-Era/octopi 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-16", "2026-12-20", "2027-01-02"]
    y-axis "stars" 130 --> 136
    line [134, 135, 133, 131, 131]
```

2026-12-04 134 → 2027-01-02 131（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9fc0df48a2a9` · [字段定义](../../DATASET.md)*
