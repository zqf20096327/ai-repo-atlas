# zeegzoog/godot-mcp

⭐ 11 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zeegzoog/godot-mcp) · 个人维护

**连接 AI 助手与 Godot 4 编辑器的 MCP 服务器**

用 Rust 编写的跨平台 MCP 服务器，以单个原生二进制发布，供 MCP 客户端（Claude Code、Claude Desktop、Cursor、VS Code 等）检查和编辑正在运行的 Godot 4 编辑器。通过 GDScript 插件经本地 WebSocket（仅回环、token 保护）暴露打开的场景，节点编辑走 EditorUndoRedoManager 可撤销；无编辑器时回退为直接调用 Godot 二进制，可校验脚本、运行项目、写入脚本/场景/资源/项目设置，并支持通过远程调试器操控运行中的游戏。要求 Godot 4.5+，按 MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个原生二进制覆盖 Windows/Linux/macOS（Intel 与 Apple Silicon），无需 Node.js 或 Python
- 编辑器桥接经 EditorUndoRedoManager，AI 修改可 Ctrl+Z 撤销
- 无头回退：校验脚本、运行项目、写脚本/场景/资源
- 工具调用并发执行，多个 godot_run_script 各起独立无头 Godot

## 适用场景

- 让 Claude Code/Cursor 等 AI 助手直接编辑 Godot 项目场景与脚本
- 对运行中的游戏做检查、暂停与脚本注入
- 用 godot_game_scenario 做可重复的试玩检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A fast, cross-platform Model Context Protocol (MCP) server, written in Rust, that lets AI assistants inspect and edi
> L11: Requirements: **Godot 4.5 or newer** (4.5 to 4.8 are tested), the godot-mcp files from the latest release, and an M
> L47: AI client <-stdio JSON-RPC-> godot-mcp <-WebSocket :<bridge port>-> addons/godot_mcp (inside the Godot editor)

## 星数曲线

```mermaid
xychart-beta
    title "zeegzoog/godot-mcp 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d830d2fd3bca` · [字段定义](../../DATASET.md)*
