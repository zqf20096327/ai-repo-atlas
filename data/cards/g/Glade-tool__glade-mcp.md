# Glade-tool/glade-mcp

⭐ 205 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Glade-tool/glade-mcp) · [官网](https://www.gladekit.com/) · 组织维护

**将 AI 客户端接入 Unity/Godot 编辑器的 MCP 服务器**

GladeKit MCP 通过编辑器桥接插件把 Claude Code、Cursor、Windsurf 等 MCP 兼容客户端连接到 Unity（2021.3+，275 个工具/20 类）或 Godot（4.4+，116 个工具/17 类）编辑器，提供场景/脚本/资源操作、一键玩法脚手架模板、截图与运行时事件验证循环、引用查找与符号重命名、构建导出，以及 GLADE.md 项目上下文与脚本语义搜索。MCP 服务器自动探测运行中的编辑器端口（Unity :8765 / Godot :8766）。核心功能免费本地运行；云智能层（RAG、跨会话记忆）需 API key。不支持的分支（如 Godot C#）需注意。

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

- Unity 275 + Godot 116 个细分工具，单服务器自动探测引擎
- 一键玩法脚手架（控制器、敌人、战斗、存档系统等）
- 验证循环：游戏视图截图、运行时事件观察、可玩性探针
- 脚本语义搜索与真正的 find_references/rename_symbol

## 适用场景

- 让 AI 编码客户端直接操作 Unity/Godot 编辑器完成场景搭建
- 通过脚手架模板快速生成玩家控制器与战斗系统
- 用截图与运行时探针让 agent 自行验证构建结果
- 对游戏项目脚本做引用查找与符号重命名重构

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Connect Cursor, Claude Code, Windsurf, Claude Desktop, and other AI clients directly to your Unity or Godot editor.
> L13: The MCP server auto-detects which editor is running (Unity on `:8765`, Godot on `:8766`) and exposes the matching t
> L178: |Feature|GladeKit MCP|unity-mcp (CoplayDev)|godot-mcp (Coding-Solo)|

## 星数曲线

```mermaid
xychart-beta
    title "Glade-tool/glade-mcp 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 194 --> 206
    line [199, 197, 198, 199, 198, 197, 195, 196, 199, 201, 203, 202, 204, 205, 205]
```

2026-12-01 199 → 2026-12-30 205（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9ad87756c734` · [字段定义](../../DATASET.md)*
