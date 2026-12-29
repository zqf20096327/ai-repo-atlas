# youichi-uda/unity-mcp-pro-plugin

⭐ 81 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/youichi-uda/unity-mcp-pro-plugin) · [官网](https://unity-mcp.abyo.net/) · 个人维护

**将 AI 助手接入 Unity 编辑器的 MCP 插件**

Unity 编辑器侧插件，通过 WebSocket 在本机 6605–6609 端口连接 Node.js MCP 服务器，使 Claude、Cursor、Windsurf、VS Code Copilot 等 MCP 客户端可操作 Unity 编辑器。提供 52 类 276 个工具（lite 模式 79 个），覆盖场景、GameObject、脚本、预制体、物理、光照、动画、材质、地形、UI、构建流水线、输入模拟、截图、测试、ECS、XR 等；场景编辑走 Unity Undo 系统，支持心跳、断线自动重连与域重载后保持连接。需配合外部 MCP 服务器使用（unity-mcp.abyo.net），要求 Unity 2021.3 LTS+ 与 Node.js 18+。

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

- 276 个工具覆盖 52 类编辑器操作，lite 模式提供 79 个
- 场景编辑接入 Unity Undo 系统，文件写入需显式 overwrite 参数
- WebSocket 连接支持心跳、指数退避自动重连与端口扫描
- 支持多编辑器实例并行（UNITY_MCP_PORT 指定端口）

## 适用场景

- 让 Claude/Cursor 等 AI 助手直接操作 Unity 编辑器做场景搭建
- 通过 AI 批量执行 GameObject、材质、光照等编辑器操作
- 在 AI 辅助流程中调用构建流水线与测试工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Unity editor plugin that connects AI assistants (Claude, Cursor, Windsurf, VS Code Copilot) to the Unity editor via 
> L71: This plugin is the **Unity-side component** of Unity MCP Pro. To use it with AI assistants, you also need the MCP s
> L91: AI Assistant  ←—stdio/MCP—→  Node.js MCP Server  ←—WebSocket—→  Unity Editor Plugin (this repo)

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/unity-mcp-pro-plugin 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-29"]
    y-axis "stars" 80 --> 83
    line [82, 81, 81]
```

2026-11-30 82 → 2026-12-29 81（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `6a32c95ef572` · [字段定义](../../DATASET.md)*
