# IvanMurzak/MCP-Plugin-dotnet

⭐ 23 · C# · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/IvanMurzak/MCP-Plugin-dotnet) · 个人维护

**让 .NET 应用把方法/数据暴露为 MCP 工具的插件与桥接服务器**

由一个嵌入运行中 .NET 应用（游戏编辑器、游戏、桌面或服务器程序）的小型库与一个独立桥接服务器组成：应用内通过 [AiTool]/[AiPrompt]/[AiResource] 特性声明工具，经 SignalR 连接桥接服务器并保持自身生命周期；AI 客户端经 MCP（stdio 或 streamable HTTP）或 REST 端点访问。支持自动重连、token/oauth 认证、工具注解校验、每工具 SKILL.md 文件。以四个 NuGet 包发布，含 DemoWebApp/DemoConsoleApp 示例，可 dotnet build 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 特性标注的 C# 方法自动生成 MCP tools/prompts/resources
- stdio 与 streamable HTTP 双 MCP 传输，另有 REST 调用端点
- SignalR 连接带自动重连，应用保持自身生命周期
- none/token/oauth 认证模式与 auth/analytics webhooks

## 适用场景

- 把游戏编辑器或桌面应用的内部方法暴露给 AI agent 调用
- 在 ASP.NET Core 应用中托管 MCP 桥接服务器
- 通过 REST 端点在脚本和测试中直接调用工具

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **MCP Plugin for .NET** lets a .NET application that is already running (a game editor, a game, a desktop or
> L9: **prompts** and **resources**. Usual MCP servers are started by the AI client as a subprocess; this one splits the
> L13: Architecture: .NET apps with McpPlugin connect to McpPlugin.Server over SignalR; AI agents and scripts reach the se

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/MCP-Plugin-dotnet 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-09", "2026-12-24"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-25 21 → 2026-12-24 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `260d74418119` · [字段定义](../../DATASET.md)*
