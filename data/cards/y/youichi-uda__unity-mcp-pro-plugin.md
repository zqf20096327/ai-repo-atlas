# youichi-uda/unity-mcp-pro-plugin

⭐ 81 · C# · MIT · 推送 2026-12-09 · [GitHub](https://github.com/youichi-uda/unity-mcp-pro-plugin) · [官网](https://unity-mcp.abyo.net/) · 个人维护

**把 Claude/Cursor 等 AI 助手接入 Unity 编辑器的 MCP 插件**

Unity 编辑器侧插件，通过 WebSocket 将 AI 助手（Claude、Cursor、Windsurf、VS Code Copilot）连接到 Unity 编辑器，配合独立的 Node.js MCP 服务器使用，向 AI 暴露 276 个工具（lite 模式 79 个）、覆盖 52 个类别：场景管理、GameObject、脚本、预制体、物理、光照、动画、材质、地形、构建管线、输入模拟、截图等。所有 AI 操作经由 Unity 的 Undo 系统以支持撤销/重做，WebSocket 带心跳与自动重连，脚本重编译后连接状态可保留，支持多编辑器多端口（6605–6609）。需 Unity 2021.3+ 与 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 276 个工具、52 个类别（lite 模式 79 个）覆盖场景/物理/构建/XR 等领域
- AI 操作全部接入 Unity Undo 系统，支持撤销/重做
- WebSocket 带心跳、指数退避自动重连与端口扫描（6605–6609）
- 域重载安全：脚本重编译后不丢失连接状态

## 适用场景

- 用 Claude 或 Cursor 等助手直接操作 Unity 编辑器完成场景与 GameObject 编辑
- 让 AI 批量处理材质、光照、预制体等编辑器任务并可通过 Ctrl+Z 撤销
- 同时运行多个 Unity 编辑器实例并分别对接 AI 助手
- 通过截图与运行时工具让 AI 观察和测试游戏运行状态

## 场景标签

 · 领域:游戏开发工具/AI 工具链

## 证据(README 行号)

> L3: Unity editor plugin that connects AI assistants (Claude, Cursor, Windsurf, VS Code Copilot) to the Unity editor via 
> L71: This plugin is the **Unity-side component** of Unity MCP Pro. To use it with AI assistants, you also need the MCP s
> L91: AI Assistant  ←—stdio/MCP—→  Node.js MCP Server  ←—WebSocket—→  Unity Editor Plugin (this repo)

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/unity-mcp-pro-plugin 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-05", "2026-12-11"]
    y-axis "stars" 80 --> 83
    line [82, 81, 81]
```

2026-11-12 82 → 2026-12-11 81（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `7aea4a0d67f5` · [字段定义](../../DATASET.md)*
