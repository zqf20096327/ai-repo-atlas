# zeeq-ai/zeeq-app

⭐ 16 · C# · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/zeeq-ai/zeeq-app) · [官网](https://zeeq.ai) · 组织维护

**为团队提供 agent 上下文使用遥测的 MCP 服务器**

Zeeq 是一个 MCP 服务器，为团队提供 agent 上下文中内容激活与使用情况的可视化遥测，追踪 agent 如何使用上下文影响代码编写，并将同一套上下文来源与遥测应用于可在 agent 循环内（而非 CI PR 流程）调用的代码审查。可自托管，技术栈集中在少数组件上，可完全运行在 Postgres 上而无需额外基础设施。源自 Motion 内部平台，其 40+ 工程师团队用于 AI 编码工具交付。本地运行依赖 Mise 安装运行时组件，后端使用 .NET 11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器形式提供 agent 上下文使用遥测
- 在 agent 循环内调用的代码审查（非 CI/PR 方式）
- 可完全运行于 Postgres，无需额外基础设施，支持自托管
- 源自 Motion 内部 agentic 编码平台并开源发布

## 适用场景

- 查看 AI 编码 agent 在团队中实际使用了哪些上下文内容
- 在 agent 循环内执行带上下文来源追踪的代码审查
- 自托管部署以监测团队 agentic 编码产出

## 场景标签

`代码审查` `Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: Zeeq ("zeek") is an MCP server that provides teams with visibility into which content is being activated and used in
> L11: The same context origin and telemetry are applied to code reviews which can be invoked *in the agent loop* (versus 
> L13: It is designed to be self hostable, relatively consolidated on a few technologies (can run entirely on Postgres; no

## 星数曲线

```mermaid
xychart-beta
    title "zeeq-ai/zeeq-app 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-29 16 → 2026-12-28 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b90b3fead9f2` · [字段定义](../../DATASET.md)*
