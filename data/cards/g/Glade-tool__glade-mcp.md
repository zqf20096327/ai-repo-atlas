# Glade-tool/glade-mcp

⭐ 204 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Glade-tool/glade-mcp) · [官网](https://www.gladekit.com/) · 组织维护

**把 MCP 客户端接入 Unity/Godot 编辑器的 MCP 服务器**

GladeKit MCP 是一个 MCP 服务器，通过编辑器桥接插件将 Claude Code、Cursor、Windsurf、Cline 等支持 MCP 的 AI 客户端连接到 Unity（2021.3+，275 个工具）或 Godot（4.3+，116 个工具）编辑器，提供场景/脚本/资源操作、一键玩法脚手架、截图验证回路、语义脚本搜索与构建导出能力。服务器自动探测运行中的编辑器端口；核心功能本地免费，云端 RAG 与跨会话记忆需付费 API key；Godot Mono/C# 项目尚不支持。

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

- Unity 275 工具（20 类）+ Godot 116 工具（17 类），单服务器自动探测引擎
- 一键玩法脚手架（控制器、敌人、战斗、菜单、存档）与截图/运行时验证回路
- 真实 find_references/rename_symbol 脚本编辑与 OpenAI 嵌入语义搜索
- 支持 Unity AI Gateway 原生在编辑器内调用全部工具

## 适用场景

- 用 Claude Code 或 Cursor 通过自然语言直接操作 Unity/Godot 编辑器
- AI 生成玩法代码后用截图与运行时探针验证效果
- 为 Godot/Unity 项目批量生成场景节点与脚本

## 场景标签

`编码 Agent` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L3: Connect Cursor, Claude Code, Windsurf, Claude Desktop, and other AI clients directly to your Unity or Godot editor.
> L11: The MCP server auto-detects which editor is running (Unity on `:8765`, Godot on `:8766`) and exposes the matching t
> L19: GladeKit MCP supports both Unity and Godot. Both bridges live in this repo: `unity-bridge/` is a UPM package, `godo

## 星数曲线

```mermaid
xychart-beta
    title "Glade-tool/glade-mcp 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 194 --> 207
    line [206, 200, 199, 197, 198, 199, 198, 197, 195, 196, 199, 201, 203, 202, 204, 204]
```

2026-11-26 206 → 2026-12-25 204（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a42089793cf3` · [字段定义](../../DATASET.md)*
