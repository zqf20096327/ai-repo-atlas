# agentlang-ai/agentlang

⭐ 59 · JavaScript · NOASSERTION · 推送 2026-10-24 · [GitHub](https://github.com/agentlang-ai/agentlang) · [官网](https://fractl.io/agentlang) · 组织维护 · 中文 README

**面向开发者的声明式 AI Agent 与 Agentic 应用 DSL**

Agentlang 是构建在 TypeScript 之上的声明式 DSL，用于定义、版本化、运行和监控 AI Agent 团队及全栈 Agentic 应用。语言内置 agent、flow、decision table、directive、scenario、glossary 等构造，用结构化模型补充自然语言指令；同时声明式定义数据模型、RBAC、工作流与自动生成 CRUD/UI。运行时编译到 Node.js（也可在浏览器运行），提供 npm CLI 安装，可将应用事件作为 MCP server 工具暴露给客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 AI Agent 定义为一等语言构造，结合 flow/decision/directive/scenario/glossary 建模
- 声明式数据模型、RBAC 与自动生成 CRUD/UI
- 内置 @public 事件的 MCP server，支持 HTTP 与 stdio 两种方式
- 通过 npm CLI 安装，编译到 Node.js 并可使用 JavaScript 生态库

## 适用场景

- 用声明式 DSL 定义多 Agent 协作的业务流程
- 构建带数据模型与权限控制的全栈 Agentic 应用
- 把应用事件作为 MCP 工具供 Claude/Cursor 等客户端调用

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: Agentlang is a declarative DSL (built on TypeScript) for creating AI Agents and full-stack Agentic Apps. With Agent
> L189: Agentlang can serve your app's `@public` events as tools of a Model Context Protocol server, so any MCP client (Cl

## 星数曲线

```mermaid
xychart-beta
    title "agentlang-ai/agentlang 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 57 --> 60
    line [59, 58, 59, 59]
```

2026-11-27 59 → 2026-12-26 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4cc1c557f7bc` · [字段定义](../../DATASET.md)*
