# youichi-uda/godot-mcp-pro

⭐ 662 · GDScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/youichi-uda/godot-mcp-pro) · [官网](https://godot-mcp.abyo.net/) · 个人维护

**让 AI 助手在 Godot 4 编辑器中建场景、写脚本并试玩游戏的 MCP 服务器**

面向 Godot 4.4+ 的 MCP 服务器与编辑器插件：AI 客户端经 stdio 或本地 HTTP 连接服务器，插件与打开的编辑器通信，提供 63 个工具覆盖场景/节点/脚本/资源/瓦片地图/动画的读写，以及运行游戏、模拟键鼠输入、读取报错与截图。带 History 标签的检查点机制可回滚 AI 修改，`setup.cmd doctor` 可无 AI 诊断连接问题。另有 $15 一次性付费完整版（209 个工具），增加 bug 重放、测试与项目分析。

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

- 63 个 MCP 工具覆盖场景、脚本、输入模拟、报错读取与截图
- History 标签逐行记录工具改动并支持选择性回滚
- Windows 包内置 Node.js，无需 Python/uv/npm install
- 同一插件供 Free 与付费完整版（209 工具）共用

## 适用场景

- 让 Claude Code/Cursor 等 AI 客户端在 Godot 工程里建场景写脚本
- AI 自动试玩游戏并修复运行报错
- 多人/多项目时按环境变量隔离编辑器连接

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 648 --> 662
    line [649, 650, 651, 650, 649, 650, 652, 653, 656, 658, 657, 658, 659, 660, 661]
```

2026-11-27 649 → 2026-12-26 661（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3c34dca6b498` · [字段定义](../../DATASET.md)*
