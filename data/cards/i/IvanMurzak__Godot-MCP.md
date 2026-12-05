# IvanMurzak/Godot-MCP

⭐ 398 · C# · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/IvanMurzak/Godot-MCP) · [官网](https://ai-game.dev) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 操作 Godot 编辑器的插件**

Godot-MCP 是 Godot 编辑器的 C# 插件，通过 MCP 协议把 Claude Code、Cursor、Codex、Copilot、Gemini 等 MCP 客户端接入 Godot 编辑器，agent 可读写场景、节点、资源与脚本，运行 dotnet build、校验 GDScript、截取视口截图并运行游戏读取错误。架构为编辑器插件经 SignalR 连接 MCP 服务器（本地 GameDev-MCP-Server 或 ai-game.dev 云中继），插件自身不开端口。要求 Godot 4.3+ 的 .NET 版编辑器与 .NET 10/8 SDK；GDScript 项目需一次性创建 C# 解决方案，Web 导出需用非 .NET 编辑器。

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

- RQL 查询/变更工具批量操作场景与节点，支持原子化可撤销编辑
- script-build 返回 dotnet 编译错误，script-validate 返回 GDScript 诊断
- 本地无账户模式或 ai-game.dev 云中继两种连接方式
- godot-cli 一键写入 Claude Code/Cursor/VS Code/Codex/Gemini 的 MCP 配置

## 适用场景

- 让 AI agent 代为搭建和修改 Godot 场景与节点
- AI 辅助编写 GDScript/C# 并自动构建排错
- 运行游戏后让 agent 读取控制台错误并修复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **Godot-MCP** connects AI agents (Claude Code, Cursor, Codex, GitHub Copilot, Gemini or any other MCP client) to the
> L10: **Requirements:** the **.NET build** of the Godot 4.3+ editor and the **.NET 10 SDK** (recommended; .NET 8 is still
> L40:  An AI agent talks MCP to a server (ai-game.dev, or a local gamedev-mcp-server); the server reaches the godot_mcp e

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Godot-MCP 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 295 --> 407
    line [320, 304, 333, 335, 337, 341, 345, 346, 350, 355, 357, 360, 372, 380, 383, 385, 387, 390, 394, 395, 396, 398, 398]
```

2026-11-02 320 → 2026-12-05 398（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `43e0c93ddbb2` · [字段定义](../../DATASET.md)*
