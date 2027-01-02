# youichi-uda/godot-mcp-pro

⭐ 666 · GDScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/youichi-uda/godot-mcp-pro) · [官网](https://godot-mcp.abyo.net/) · 个人维护

**让 AI 编程助手在 Godot 4 编辑器内建场景、写脚本并试玩游戏的 MCP 服务器**

由 MCP 服务器（server/）与 Godot 编辑器插件（addons/godot_mcp/）组成：AI 客户端通过 stdio 或 HTTP 连接服务器，服务器监听本地端口并与插件通信，从而操作场景树、节点属性、脚本、资源、tilemap、动画等；AI 可对运行中的游戏读取节点与变量、模拟键鼠输入、截屏并读取 Godot 的编译错误。免费版含 63 个工具，付费完整版（一次性 $15）另含 146 个工具，覆盖 bug 重放、测试、项目分析等。提供 Windows/macOS/Linux 安装脚本与源码构建两条路径。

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

- 63 个 MCP 工具，覆盖场景、节点、脚本、输入模拟、运行中游戏读取与截图
- 编辑器内 History 面板记录 AI 更改并支持逐文件回滚（带 .godot_mcp/ 检查点目录）
- check_connection 与 setup.cmd doctor 用于无 AI 排查连接问题
- 支持 Claude Code、Codex、Cursor 等 12 种以上 MCP 客户端

## 适用场景

- 让 AI 助手在 Godot 项目里生成场景与 GDScript/C# 脚本
- AI 通过模拟输入试玩游戏并读取报错后自行修复
- 多个 AI 客户端同时连接同一编辑器协作开发

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: A free MCP server and editor plugin for Godot 4.4 and later. Your AI assistant works in the Godot editor you have op
> L11: - Works with Claude Code, Codex, Claude Desktop, Cursor, VS Code, Antigravity, Gemini CLI, Windsurf, Junie, OpenCod
> L14: This repository holds the **Free Edition**: the server in `server/` and the plugin in `addons/godot_mcp/`. There is

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/godot-mcp-pro 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 648 --> 667
    line [649, 650, 652, 653, 656, 658, 657, 658, 659, 660, 661, 662, 663, 665, 666, 666]
```

2026-12-04 649 → 2027-01-02 666（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e1cf2e0386b1` · [字段定义](../../DATASET.md)*
