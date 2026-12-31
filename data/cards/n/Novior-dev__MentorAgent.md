# Novior-dev/MentorAgent

⭐ 16 · C# · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Novior-dev/MentorAgent) · [官网](https://mentoragent.net/) · 组织维护

**.NET 库：把 C# 方法变成带角色与人工确认的 AI 工具**

MentorAgent 是一个开源 .NET 库，将应用中的 C# 方法注册为 AI agent 可调用的工具，并在每个方法上声明允许的角色与是否需用户确认，校验在应用层而非提示词中执行。内置 Blazor/MAUI 聊天组件，其他前端可经 SignalR、SSE 接入，外部 agent 经 MCP、A2A 访问同一工具并受相同规则约束；确认类操作对 MCP/A2A 调用方不开放。许可与拒绝决策可通过 IMentorActionObserver 记录用于审计。基于 Microsoft Agent Framework 构建，要求 .NET 10 与 IChatClient 模型后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C# 方法经 [MentorAction] 声明变为 agent 工具，附带角色与确认规则
- 角色双重校验：工具仅向持有角色的登录用户提供，调用前再校验一次
- 写操作默认等待用户在聊天中确认；MCP/A2A 调用方无法确认则不暴露
- 同一 AddMentorAgent() 配置多 agent 团队、RAG、记忆与成本控制

## 适用场景

- 在企业 .NET 应用中让 AI 助手按用户角色操作业务方法
- 对 AI 会改数据的操作要求人工确认并留存审计记录
- 用同一套工具同时服务内嵌聊天组件与外部 agent（MCP/A2A）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: MentorAgent is an open-source .NET library that puts AI agents inside your applications, under your rules: your C#
> L42: MentorAgent is built on Microsoft Agent Framework, which gives agents, workflows and the protocols. MentorAgent add
> L64: dotnet add package Novior.MentorAgent

## 星数曲线

```mermaid
xychart-beta
    title "Novior-dev/MentorAgent 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `43e85cf02a42` · [字段定义](../../DATASET.md)*
