# youichi-uda/godot-mcp-pro

⭐ 659 · GDScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/youichi-uda/godot-mcp-pro) · [官网](https://godot-mcp.abyo.net/) · 个人维护

**让 AI 客户端在 Godot 4 编辑器中建场景、写脚本、试玩游戏**

一个面向 Godot 4.4+ 的 MCP 服务器与编辑器插件：AI 客户端通过 stdio/HTTP 连接本地服务器，服务器与打开的 Godot 编辑器通信，提供 63 个工具覆盖场景/节点/脚本/资源/动画/Tiled 地图操作、运行中游戏读取、模拟键鼠输入、截图与错误读取。提供连接诊断与 undo 检查点机制（History 面板逐文件回滚）。另含付费完整版（$15 买断），增加 bug 回放、测试、项目分析等约 145 个工具。Windows 下载包内置 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63 个 MCP 工具覆盖场景、节点、脚本、输入模拟、截图与错误读取
- History 面板记录 AI 改动并支持逐文件回滚（checkpoint 机制）
- setup.cmd doctor 提供无需 AI 的连接诊断与修复
- 付费完整版增加 bug 回放、测试场景与项目分析工具

## 适用场景

- 用对话式 AI 在 Godot 中搭建关卡并自动试玩验证
- 让 AI 读取运行时报错并修复 GDScript/C# 代码
- 对 AI 修改过的场景与脚本做检查点回滚

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A free MCP server and editor plugin for Godot 4.4 and later. Your AI assistant works in the Godot editor you have op
> L9: - Works with Claude Code, Codex, Claude Desktop, Cursor, VS Code, Antigravity, Gemini CLI, Windsurf, Junie, OpenCode
> L97: How it works: the client starts the server (stdio). The server listens on the first free port from 6505 to 6509 on 

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/godot-mcp-pro 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 648 --> 660
    line [649, 650, 651, 650, 649, 650, 652, 653, 656, 658, 657, 658, 659, 659]
```

2026-11-24 649 → 2026-12-23 659（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6e23b2e36983` · [字段定义](../../DATASET.md)*
