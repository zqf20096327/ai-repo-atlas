# clawdotnet/SharpClawCode

⭐ 110 · C# · MIT · 推送 2026-11-26 · [GitHub](https://github.com/clawdotnet/SharpClawCode) · 组织维护

**面向 .NET 开发者的 C# coding-agent 运行时与 CLI**

以 .NET 10 / C# 13 构建的编码代理运行时，提供 CLI 与可嵌入 SDK 两种形态。核心机制包括持久会话（checkpoint、append-only 事件日志）、带权限审批的工具执行、模型提供方抽象、MCP 服务器注册与托管、插件/技能扩展，以及 Roslyn 符号级 .NET 代码智能。要求 .NET SDK 10，可通过 NuGet 工具、原生二进制包或源码构建安装；语义加载与构建验证仍需 .NET SDK。面向构建 AI 开发者工具、agentic CLI 和 MCP 工作流的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久会话模型：checkpoint、append-only 事件日志与恢复编排
- 权限模式与审批门控（readOnly/workspaceWrite/dangerFullAccess）
- 提供方抽象支持 Anthropic 与 OpenAI 兼容后端，本地目录含 Ollama、llama.cpp
- Roslyn 符号解析、引用查找与带撤销的重命名

## 适用场景

- 为 .NET 生态构建可嵌入的编码助手后端
- 运行本地或托管的多会话编码代理 CLI
- 搭建带权限审计的 MCP 客户端/运行时
- 通过 spec 模式把提示转化为结构化设计文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: SharpClaw Code is a C# and .NET-native coding agent runtime for teams building AI developer tools, agentic CLIs, and
> L112: |Provider abstraction|Run against Anthropic and OpenAI-compatible backends through a typed runtime surface|
> L116: |.NET intelligence|Resolve exact Roslyn symbols, find references and hierarchy, inspect compiler diagnostics, and 

## 星数曲线

```mermaid
xychart-beta
    title "clawdotnet/SharpClawCode 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 104 --> 111
    line [105, 106, 107, 105, 110, 110]
```

2026-10-27 105 → 2026-11-29 110（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b48cf14e0991` · [字段定义](../../DATASET.md)*
