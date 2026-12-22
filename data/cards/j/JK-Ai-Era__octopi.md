# JK-Ai-Era/octopi

⭐ 131 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/JK-Ai-Era/octopi) · [官网](https://octopi-agent.com/en/) · 个人维护 · 中文 README

**面向开发者的 agent 运行时引擎：会话、记忆与治理一体**

Octopi 定位为可嵌入产品的 agent 引擎（组件），而非独立应用：提供会话连续性、Memory/Cognition/Wisdom 学习基底（SQLite 存储）、可检查的上下文管线、不可绕过的权限治理与无人值守监督。Host 负责身份与 IAM，引擎通过结构化 Intent 接收请求。提供 npm 安装、CLI 初始化向导（CLI/Web 两种模式）、网关与 Web 控制台、TUI 聊天、headless 单次运行（以退出码与 JSON 摘要为契约）以及 TypeScript 库接口。Agent 以目录与 Markdown 文件定义；多进程共享会话存储的跨进程锁尚未实现。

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

- 会话、记忆、上下文、工具、安全、预算、监督作为引擎内置运行时概念
- Agent 以目录+Markdown 定义，人格与技能可 diff/版本化
- octopi run 提供 headless 执行，退出码 0-6 区分失败类别并输出 JSON 摘要
- 工具接入含内置 harness 工具、host 注册与 MCP 服务器（命名空间隔离）

## 适用场景

- 在自己的产品中嵌入带持久会话与记忆的 agent 运行时
- CI/脚本中以 headless 方式运行单次 agent 任务
- 为团队或组织部署带共享知识库的多用户 agent 服务
- 通过 MCP 服务器为 agent 扩展外部工具

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L34: Octopi is an **agent engine** — a component you build AI-powered
> L43: ```text
> L183: import { AgentBuilder, JsonlSessionStore, OpenAIProvider } from 'octopi-agent';

## 星数曲线

```mermaid
xychart-beta
    title "JK-Ai-Era/octopi 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 94 --> 138
    line [97, 107, 116, 124, 133, 134, 135, 133, 131, 131]
```

2026-11-28 97 → 2026-12-22 131（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c9337502b6a0` · [字段定义](../../DATASET.md)*
