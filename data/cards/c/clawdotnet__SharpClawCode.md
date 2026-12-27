# clawdotnet/SharpClawCode

⭐ 113 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/clawdotnet/SharpClawCode) · 组织维护

**C#/.NET 编码 agent 运行时：构建 AI 开发者工具与 MCP 工作流**

基于 .NET 10 与 Microsoft Agent Framework 的开源编码 agent 运行时与可嵌入 SDK，提供持久会话、权限感知的工具执行、提供者抽象、结构化遥测与 CLI 界面；支持 Anthropic 与 OpenAI 兼容后端，可托管 MCP 服务器、发现插件与技能，包含 Roslyn 代码智能与构建/测试验证流程。面向需要 C# 编码 agent 运行时、AI CLI 工具与 MCP 工作流的团队。分发方式包括 NuGet dotnet tool、原生二进制归档与源码构建。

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

- 持久会话、检查点、append-only 事件日志与恢复编排
- 权限模式与审批门控的工具执行（readOnly/workspaceWrite/dangerFullAccess）
- 通过 IModelProvider 抽象接入 Anthropic 与 OpenAI 兼容后端，支持 Ollama/llama.cpp 本地运行时目录
- MCP 服务器生命周期管理与插件/技能发现，另提供可嵌入 SDK 与 HTTP/SSE 端点

## 适用场景

- 为 .NET 生态构建 C# 编码助手与 agentic CLI 工具
- 托管 MCP 服务器并做权限感知的工具调用
- 为 agent 工作流添加会话持久化与可审计性
- 本地编辑器后端或多租户嵌入式服务中承载 agent 运行时

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: SharpClaw Code is a C# and .NET-native coding agent runtime for teams building AI developer tools, agentic CLIs, and
> L16: SharpClaw Code is an open-source runtime for building and operating coding-agent experiences in the .NET ecosystem.
> L112: |Provider abstraction|Run against Anthropic and OpenAI-compatible backends through a typed runtime surface|

## 星数曲线

```mermaid
xychart-beta
    title "clawdotnet/SharpClawCode 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-27"]
    y-axis "stars" 109 --> 114
    line [110, 111, 112, 113, 113]
```

2026-11-28 110 → 2026-12-27 113（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2221f4d4121f` · [字段定义](../../DATASET.md)*
