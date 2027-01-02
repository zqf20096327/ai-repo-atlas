# IvanMurzak/Godot-MCP

⭐ 482 · C# · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/IvanMurzak/Godot-MCP) · [官网](https://ai-game.dev) · 个人维护

**把 AI agent 接入 Godot 编辑器的 MCP 插件，用 AI 操作场景与脚本**

Godot 引擎的编辑器插件（C# 编写），通过 MCP 协议将 Claude Code、Cursor、Codex 等 AI 客户端连接到 Godot 编辑器。Agent 可读写场景、节点、资源与 GDScript/C# 脚本，执行 dotnet build、运行游戏、读取错误与截图。连接方式二选一：本地服务器（仅 loopback，支持 token 鉴权）或默认的 ai-game.dev 云中继（免费、无遥测声明，但记录请求元数据）。安装依赖 Godot 4.3+ 的 .NET 版编辑器与 .NET SDK，配套 godot-cli（需 Node.js 22.14+）负责安装插件与生成客户端 MCP 配置。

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

- RQL 查询/变更工具对场景与节点做可撤销的原子编辑
- script-build 返回编译错误，script-validate 返回 GDScript 诊断
- 视口/相机/单节点三种截图返回给 agent
- 本地服务器与 ai-game.dev 云中继两种连接模式

## 适用场景

- 让 AI agent 在 Godot 里批量改场景、节点与项目设置
- 让 agent 写 GDScript/C# 并根据编译错误自动修复
- 运行游戏后让 agent 读日志和截图排查错误

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **Godot-MCP** connects AI agents (Claude Code, Cursor, Codex, GitHub Copilot, Gemini or any other MCP client) to the
> L40:  An AI agent talks MCP to a server (ai-game.dev, or a local gamedev-mcp-server); the server reaches the godot_mcp e

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Godot-MCP 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 390 --> 490
    line [398, 401, 403, 409, 410, 414, 419, 423, 426, 433, 440, 446, 450, 453, 454, 456, 457, 460, 464, 467, 470, 476, 479, 482, 482]
```

2026-12-04 398 → 2027-01-02 482（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4ffc3068b819` · [字段定义](../../DATASET.md)*
