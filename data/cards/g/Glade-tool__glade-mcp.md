# Glade-tool/glade-mcp

⭐ 202 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Glade-tool/glade-mcp) · [官网](https://www.gladekit.com/) · 组织维护

**将 MCP 客户端接入 Unity/Godot 编辑器的工具服务器**

以 MCP 服务器形式运行，把 Claude Code、Cursor、Windsurf 等 AI 客户端连接到 Unity 或 Godot 编辑器，自动探测正在运行的引擎并暴露对应工具集：Unity 提供 275 个工具（20 类），Godot 提供 116 个原生工具（17 类）。附带引擎感知系统提示、GLADE.md 项目上下文、脚本语义搜索、一键 gameplay 脚手架模板，以及基于截图与运行时事件观察的验证回路。核心功能免费且本地运行；云端 RAG 与跨会话记忆层需 API key。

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

- Unity 275 个工具 + Godot 116 个工具，服务器自动探测运行中的引擎
- 一键 gameplay 脚手架（控制器、敌人、菜单、存档系统等）
- 验证回路：游戏视图截图、运行时事件流、可玩性探测
- 脚本语义搜索（OpenAI embeddings，需自带 key）与 find_references/rename_symbol

## 适用场景

- 让 AI 客户端直接在编辑器内搭建场景、编写脚本
- 用截图与运行时观察让 agent 验证自己构建的内容
- 为 Unity/Godot 项目生成常用游戏机制模板

## 场景标签

`编码 Agent` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L3: Connect Cursor, Claude Code, Windsurf, Claude Desktop, and other AI clients directly to your Unity or Godot editor.
> L11: The MCP server auto-detects which editor is running (Unity on `:8765`, Godot on `:8766`) and exposes the matching t

## 星数曲线

```mermaid
xychart-beta
    title "Glade-tool/glade-mcp 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 194 --> 207
    line [204, 206, 200, 199, 197, 198, 199, 198, 197, 195, 196, 199, 201, 203, 202, 202]
```

2026-11-24 204 → 2026-12-23 202（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `767d2aff27a3` · [字段定义](../../DATASET.md)*
