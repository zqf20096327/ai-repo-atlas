# youichi-uda/godot-mcp-pro

⭐ 656 · GDScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/youichi-uda/godot-mcp-pro) · [官网](https://godot-mcp.abyo.net/) · 个人维护

**连接 Claude 等 AI 助手与 Godot 4 编辑器的 MCP 服务器**

MCP 服务器加 Godot 编辑器插件：AI 助手经 stdio/MCP 连接 Node.js 服务器，服务器经 WebSocket:6505 连接 Godot 插件，提供 194 个工具覆盖项目、场景、节点、脚本、编辑器、输入模拟、运行时分析等类别；支持 Full/3D/Lite/Minimal 四种模式适配不同客户端工具数上限，并提供 CLI 模式作为 MCP 之外的途径。公开仓库只含免费 Godot 插件，MCP 服务器（Node.js 预构建版）随一次性付费包分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 194 个工具覆盖场景/节点/脚本/编辑器/输入模拟/运行时分析
- WebSocket 实时连接，直接调用 Godot 编辑器 API 与 UndoRedo
- 四种工具模式适配不同客户端的工具数上限
- CLI 模式支持无 MCP 能力的客户端，经 --help 渐进发现能力

## 适用场景

- 用 Claude Code 通过自然语言在 Godot 编辑器中搭建游戏
- 让 AI 通过截图对比与输入回放进行游戏测试
- 为工具数受限的客户端选择 Lite/Minimal 模式接入编辑器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Premium MCP (Model Context Protocol) server for AI-powered Godot game development. Connects AI assistants like Claud
> L17: AI Assistant ←—stdio/MCP—→ Node.js Server ←—WebSocket:6505—→ Godot Editor Plugin
> L26: > ⚠️ **This public repo only contains the free Godot addon/plugin.** The MCP server (Node.js, required to connect A

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/godot-mcp-pro 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 640 --> 657
    line [641, 643, 644, 645, 647, 648, 649, 650, 651, 650, 649, 650, 652, 653, 656, 656]
```

2026-11-12 641 → 2026-12-11 656（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8dccbcf1dd93` · [字段定义](../../DATASET.md)*
