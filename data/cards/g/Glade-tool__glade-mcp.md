# Glade-tool/glade-mcp

⭐ 214 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Glade-tool/glade-mcp) · [官网](https://www.gladekit.com/) · 组织维护

**把 MCP 兼容 AI 客户端接入 Unity/Godot 编辑器的 MCP 服务器**

GladeKit MCP 是一个模型上下文协议（MCP）服务器，通过编辑器桥接把 Cursor、Claude Code、Windsurf、Claude Desktop、Cline、VS Code 等 AI 客户端连接到 Unity（2021.3+，275 个工具）或 Godot（4.4+，116 个工具）编辑器。服务器自动探测运行中的引擎（Unity :8765 / Godot :8766）并暴露对应工具集，覆盖场景/节点/脚本/资源编辑、语义脚本搜索、验证循环（截图与运行时观测）、一键玩法脚手架与构建导出。核心功能本地免费，云端 RAG 与跨会话记忆需 API key。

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

- Unity 275 个工具（20 类）+ Godot 116 个工具（17 类），服务器自动探测引擎
- 验证循环：look_at_game_view 截图、运行时事件观测、可玩性探测
- 一键玩法脚手架（控制器、敌人、战斗、菜单、存档）与真实 find_references/rename_symbol
- 支持 Claude Code、Cursor、Windsurf、Claude Desktop、Cline、VS Code 等多客户端配置

## 适用场景

- 让 AI 编程客户端直接操作 Unity/Godot 编辑器搭建场景与脚本
- 通过 AI 代理完成构建导出前的验证与修复循环
- 为游戏项目接入 GLADE.md 项目上下文与语义脚本搜索

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Connect Cursor, Claude Code, Windsurf, Claude Desktop, and other AI clients directly to your Unity or Godot editor.
> L13: The MCP server auto-detects which editor is running (Unity on `:8765`, Godot on `:8766`) and exposes the matching t
> L197: All core features are **free and local**. The cloud intelligence layer is optional and requires a `GLADEKIT_API_KE

## 星数曲线

```mermaid
xychart-beta
    title "Glade-tool/glade-mcp 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 194 --> 211
    line [198, 199, 198, 197, 195, 196, 199, 201, 203, 202, 204, 205, 209, 210, 210]
```

2026-12-04 198 → 2027-01-02 210（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f1eff0dd36ba` · [字段定义](../../DATASET.md)*
