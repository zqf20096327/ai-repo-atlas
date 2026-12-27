# Glade-tool/glade-mcp

⭐ 205 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Glade-tool/glade-mcp) · [官网](https://www.gladekit.com/) · 组织维护

**MCP 服务器：把 AI 编程客户端接入 Unity/Godot 编辑器**

一个 MCP 服务器，通过各引擎的编辑器桥接插件（Unity UPM 包 / Godot addon）连接 AI 客户端与游戏引擎编辑器。Unity 侧提供 275 个工具、Godot 侧提供 116 个工具，含场景/脚本/资源/物理等编辑操作、一键游戏脚手架模板、截图验证循环、语义脚本搜索与项目上下文。服务器自动探测运行中的引擎（端口 8765/8766），采用会话令牌认证。核心功能免费且本地运行，云智能层（RAG、跨会话记忆）需 API key 付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Unity 275 个工具 + Godot 116 个工具，自动探测引擎
- 一键游戏脚手架（控制器、敌人、菜单、存档系统等）
- look_at_game_view 截图与运行时事件观察的验证循环
- 语义脚本搜索（OpenAI embeddings，自带 key）

## 适用场景

- 让 Claude Code/Cursor 等 AI 客户端直接操作 Unity 或 Godot 编辑器
- 用 AI 生成并验证游戏玩法代码后导出构建
- 在编辑器内做语义搜索与符号级脚本重构

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Connect Cursor, Claude Code, Windsurf, Claude Desktop, and other AI clients directly to your Unity or Godot editor.
> L13: The MCP server auto-detects which editor is running (Unity on `:8765`, Godot on `:8766`) and exposes the matching t

## 星数曲线

```mermaid
xychart-beta
    title "Glade-tool/glade-mcp 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 194 --> 206
    line [200, 199, 197, 198, 199, 198, 197, 195, 196, 199, 201, 203, 202, 204, 205, 205]
```

2026-11-28 200 → 2026-12-27 205（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0af74efe3631` · [字段定义](../../DATASET.md)*
