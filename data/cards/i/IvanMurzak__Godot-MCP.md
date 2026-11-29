# IvanMurzak/Godot-MCP

⭐ 390 · C# · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/IvanMurzak/Godot-MCP) · [官网](https://ai-game.dev) · 个人维护

**给 Godot 开发者接入 MCP 客户端代理操作编辑器**

Godot 引擎的编辑器插件（C# addon）加配套 CLI（godot-cli），通过 MCP 协议把 Claude Code、Cursor 等代理客户端连接到 Godot 编辑器，代理可读取与修改场景、节点、资源与脚本，执行 C# 构建与编辑器内 C# 执行，查看视口/相机截图，读取运行中游戏的日志与错误。连接方式为本地服务器（默认 loopback、可设 token）或 ai-game.dev 云中继。要求 Godot 4.3+ 的 .NET 版编辑器与 .NET 8/10 SDK；可选 CLI 需 Node.js 22.14+。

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

- 通过 MCP 让代理读写场景/节点/资源/脚本并构建 C#
- RQL 查询语言工具（rql-query/rql-mutate/rql-schema）
- 本地服务器与 ai-game.dev 云中继两种连接模式
- 支持 Claude Code、Cursor、Codex、VS Code Copilot、Gemini CLI 等客户端配置生成

## 适用场景

- 让 AI 代理代为创建与修改 Godot 场景和节点
- 让代理编写并验证 GDScript/C# 脚本、修复编译错误
- 无头模式下用 godot-cli 在终端批量执行编辑器操作
- 运行游戏并让代理读取运行时错误后修复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Godot MCP: AI agents work in the Godot editor through the godot_mcp addon
> L8: **Godot-MCP** connects AI agents (Claude Code, Cursor, Codex, GitHub Copilot, Gemini or any other MCP client) to the
> L40:  An AI agent talks MCP to a server (ai-game.dev, or a local gamedev-mcp-server); the server reaches the godot_mcp e

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Godot-MCP 星数(近 24 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 296 --> 398
    line [309, 310, 313, 316, 317, 320, 304, 333, 335, 337, 341, 345, 346, 350, 355, 357, 360, 372, 380, 383, 385, 387, 390, 390]
```

2026-10-27 309 → 2026-11-29 390（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d3d5dcdf582c` · [字段定义](../../DATASET.md)*
