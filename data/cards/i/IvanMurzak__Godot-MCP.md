# IvanMurzak/Godot-MCP

⭐ 403 · C# · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/IvanMurzak/Godot-MCP) · [官网](https://ai-game.dev) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 操作 Godot 编辑器的 C# 插件**

Godot 编辑器插件加配套 CLI（godot-cli），通过 MCP 协议将 Claude Code、Cursor 等 AI agent 接入 Godot 编辑器：agent 可读写场景、节点、资源与脚本（GDScript 与 C#）、执行 dotnet build 并返回编译错误、截取视口/相机/单节点截图、读取运行中游戏的日志与运行时错误。连接方式为本地 gamedev-mcp-server（loopback）或 ai-game.dev 云中继两种。要求 Godot 4.3+ 的 .NET 编辑器与 .NET 10（或 8）SDK；GDScript 项目需一次性创建 C# 解决方案以承载插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RQL 查询/变更工具操作场景与节点，编辑原子可撤销
- script-build 返回 dotnet 编译错误，script-validate 检查 GDScript
- 视口/相机/隔离节点三种截图回传给 agent
- 本地服务器或 ai-game.dev 云中继两种连接模式，无遥测

## 适用场景

- 用自然语言让 agent 建场景、改节点、配项目设置
- 让 agent 修复 C# 编译错误和运行时错误
- 离线或隔离环境下用本地服务器配合 agent 开发游戏

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **Godot-MCP** connects AI agents (Claude Code, Cursor, Codex, GitHub Copilot, Gemini or any other MCP client) to the
> L42: The addon connects out to an MCP server, and your agent connects to the same server and calls the addon's tools. Th
> L10: **Requirements:** the **.NET build** of the Godot 4.3+ editor and the **.NET 10 SDK** (recommended; .NET 8 is still

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Godot-MCP 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 326 --> 410
    line [333, 335, 337, 341, 345, 346, 350, 355, 357, 360, 372, 380, 383, 385, 387, 390, 394, 395, 396, 398, 401, 403, 403]
```

2026-11-08 333 → 2026-12-08 403（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `986ada6f6031` · [字段定义](../../DATASET.md)*
