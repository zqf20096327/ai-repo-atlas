# IvanMurzak/Godot-MCP

⭐ 460 · C# · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/IvanMurzak/Godot-MCP) · [官网](https://ai-game.dev) · 个人维护

**把 AI agent 接入 Godot 编辑器的 MCP 插件与 CLI**

以 Godot 编辑器插件加配套 CLI 形式提供，通过 MCP 协议把 Claude Code、Cursor 等 agent 客户端连接到 Godot 编辑器，使 agent 能读写场景、节点、资源与脚本，执行 C# 构建与编辑器内运行，截取视口画面并读取运行日志。要求 Godot 4.3+ 的 .NET 版编辑器与 .NET SDK（GDScript 项目也需一次性建立 C# solution）。连接方式可选本地服务器（默认 loopback，可配 token）或 ai-game.dev 云中继，中继仅路由调用并记录请求元数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RQL 查询/变更工具支持场景、节点、资源的批量读写，官方评测显示任务约 2-3 次工具调用
- script-build/script-validate 提供 C# 编译与 GDScript 解析诊断回传
- screenshot-viewport/camera/isolated 将渲染结果返回给 agent
- 本地服务器与 ai-game.dev 云中继两种连接模式，无遥测

## 适用场景

- 让 Claude Code 等 agent 在 Godot 项目里代为搭建场景和节点
- 让 agent 编写并修复 GDScript/C# 脚本与编译错误
- 让 agent 运行游戏、读取报错并自动修复
- 批量修改节点属性（如按名称批量隐藏节点）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **Godot-MCP** connects AI agents (Claude Code, Cursor, Codex, GitHub Copilot, Gemini or any other MCP client) to the
> L42: The addon connects out to an MCP server, and your agent connects to the same server and calls the addon's tools. Th
> L156: **Coverage:** the agent can do virtually anything you can do in the Godot editor: scenes, nodes, resources, projec

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Godot-MCP 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 376 --> 464
    line [383, 385, 387, 390, 394, 395, 396, 398, 401, 403, 409, 410, 414, 419, 423, 426, 433, 440, 446, 450, 453, 454, 456, 457]
```

2026-11-25 383 → 2026-12-24 457（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `86380d01c29c` · [字段定义](../../DATASET.md)*
