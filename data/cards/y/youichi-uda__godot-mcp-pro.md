# youichi-uda/godot-mcp-pro

⭐ 662 · GDScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/youichi-uda/godot-mcp-pro) · [官网](https://godot-mcp.abyo.net/) · 个人维护

**让 AI 助手在 Godot 4 编辑器内建场景、写脚本、跑游戏试玩**

面向 Godot 4.4+ 的 MCP 服务器与编辑器插件：AI 客户端经 stdio 或本地 HTTP 连接服务器，插件再连到已打开的编辑器，提供 63 个工具覆盖场景、节点、脚本（GDScript/C#）、资源、tilemap、动画、运行中游戏与模拟输入；编辑器面板提供 History 检查点可逐文件回退 AI 改动。Windows 包内置 Node.js，macOS/Linux 安装脚本可下载；提供 setup.cmd/doctor/repair/undo 子命令做诊断与修复。免费版即本仓库，另有 209 工具的一次性付费完整版（bug 重放、测试、项目分析等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63 个 MCP 工具覆盖场景/脚本/运行游戏/模拟输入/截图/错误读取
- 编辑器内 History 检查点回退 AI 改动（存于 .godot_mcp/，Git 忽略）
- check_connection 与 setup.cmd doctor 无 AI 也可诊断连接问题
- 本地运行、无账号无遥测，支持十余种 MCP 客户端

## 适用场景

- 让 Claude Code/Cursor 等客户端直接操作 Godot 编辑器搭关卡、写脚本
- AI 自动运行游戏、读报错并修复
- 回退或审计 AI 对场景/脚本/项目设置做出的修改

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A free MCP server and editor plugin for Godot 4.4 and later. Your AI assistant works in the Godot editor you have op
> L9: - Works with Claude Code, Codex, Claude Desktop, Cursor, VS Code, Antigravity, Gemini CLI, Windsurf, Junie, OpenCode
> L12: This repository holds the **Free Edition**: the server in `server/` and the plugin in `addons/godot_mcp/`. There is

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/godot-mcp-pro 星数(近 15 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 648 --> 663
    line [650, 651, 650, 649, 650, 652, 653, 656, 658, 657, 658, 659, 660, 661, 662]
```

2026-11-28 650 → 2026-12-27 662（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1f33f78e5b96` · [字段定义](../../DATASET.md)*
