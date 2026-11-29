# youichi-uda/unity-mcp-pro-plugin

⭐ 82 · C# · MIT · 推送 2026-11-28 · [GitHub](https://github.com/youichi-uda/unity-mcp-pro-plugin) · [官网](https://unity-mcp.abyo.net/) · 个人维护

**将 AI 助手接入 Unity 编辑器的 MCP 插件（276 工具）**

Unity 编辑器插件，通过 WebSocket 将 Claude、Cursor、Windsurf、VS Code Copilot 等 MCP 兼容客户端接入 Unity 编辑器，提供 276 个工具、覆盖 52 个类别（lite 模式 79 个），含场景、GameObject、脚本、预制体、物理、光照、动画、材质、地形、粒子、UI、构建管线、输入模拟、截图、测试、ECS、XR 等。所有 AI 操作走 Unity Undo 系统；插件为 Unity 侧组件，需另行获取并构建 Node.js MCP server（npm install && npm run build）。要求 Unity 2021.3+ 与 Node.js 18+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 276 个工具覆盖 52 个类别，lite 模式 79 个
- 所有操作经 Unity Undo 系统，支持完整撤销/重做
- WebSocket 心跳、指数退避自动重连、多编辑器端口 6605–6609
- 支持 Unity 2022/2023/Unity 6（Built-in/URP/HDRP），内置 Server Setup 窗口

## 适用场景

- 让 Cursor/Claude 等 AI 客户端直接操作 Unity 场景与 GameObject
- 通过 AI 批量管理材质、预制体与光照设置
- 多开 Unity 编辑器时按端口分别接入 AI 客户端
- AI 辅助执行构建管线与测试流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Unity editor plugin that connects AI assistants (Claude, Cursor, Windsurf, VS Code Copilot) to the Unity editor via 
> L71: This plugin is the **Unity-side component** of Unity MCP Pro. To use it with AI assistants, you also need the MCP s
> L91: AI Assistant  ←—stdio/MCP—→  Node.js MCP Server  ←—WebSocket—→  Unity Editor Plugin (this repo)

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/unity-mcp-pro-plugin 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-01", "2026-11-08", "2026-11-10", "2026-11-29"]
    y-axis "stars" 81 --> 84
    line [82, 83, 82, 83, 82, 82]
```

2026-10-27 82 → 2026-11-29 82（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d4ca18700ba6` · [字段定义](../../DATASET.md)*
