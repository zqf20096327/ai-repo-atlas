# youichi-uda/unity-mcp-pro-plugin

⭐ 81 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/youichi-uda/unity-mcp-pro-plugin) · [官网](https://unity-mcp.abyo.net/) · 个人维护

**将 Claude/Cursor 等 AI 助手接入 Unity 编辑器的 MCP 插件**

Unity 编辑器端插件，通过 WebSocket 与 Node.js MCP 服务器通信，使 Claude、Cursor、Windsurf、VS Code Copilot 等 MCP 客户端可操作 Unity 编辑器：共 276 个工具、52 个类别（lite 模式 79 个），覆盖场景管理、GameObject、脚本、Prefab、物理、光照、动画、材质、地形、粒子、音频、UI、构建管线、输入模拟、截图、测试、ECS、XR 等。编辑操作走 Unity Undo 系统，写文件默认拒绝覆盖；连接层提供心跳、指数退避自动重连与多编辑器端口（6605–6609）。需 Unity 2021.3+ 与配套 MCP 服务器（Node.js 20+）。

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

- 276 个 MCP 工具、52 个类别（lite 模式 79 个）
- 经 WebSocket 连接编辑器，支持心跳、自动重连与端口扫描
- 场景编辑接入 Unity Undo 系统，文件写入需显式 overwrite
- 内置编辑器窗口配置 MCP 服务器与 IDE 集成

## 适用场景

- 让 AI 助手直接在 Unity 编辑器里建场景、改脚本、调材质
- 多开 Unity 编辑器时按端口分别连接不同实例
- 在 Cursor/Claude 等客户端中自动化 Unity 构建与测试流程

## 场景标签

 · 领域:游戏开发/AI 助手接入

## 证据(README 行号)

> L3: Unity editor plugin that connects AI assistants (Claude, Cursor, Windsurf, VS Code Copilot) to the Unity editor via 
> L71: This plugin is the **Unity-side component** of Unity MCP Pro. To use it with AI assistants, you also need the MCP s
> L91: AI Assistant  ←—stdio/MCP—→  Node.js MCP Server  ←—WebSocket—→  Unity Editor Plugin (this repo)

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/unity-mcp-pro-plugin 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-31"]
    y-axis "stars" 80 --> 83
    line [82, 81, 81]
```

2026-12-02 82 → 2026-12-31 81（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7c00e9c166fa` · [字段定义](../../DATASET.md)*
