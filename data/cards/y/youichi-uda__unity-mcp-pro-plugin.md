# youichi-uda/unity-mcp-pro-plugin

⭐ 81 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/youichi-uda/unity-mcp-pro-plugin) · [官网](https://unity-mcp.abyo.net/) · 个人维护

**让 AI 助手通过 MCP 操作 Unity 编辑器的插件**

Unity 编辑器插件，通过 WebSocket 将 Claude、Cursor 等 MCP 兼容客户端接入 Unity 编辑器。插件侧提供 276 个工具、52 个类别（lite 模式 79 个），覆盖场景、GameObject、脚本、预制体、物理、光照、动画、材质、地形、粒子、音频、UI、构建流水线、输入模拟、截图、测试、2D、Timeline、样条、ECS、Netcode、XR 等。编辑操作经 Unity Undo 系统可撤销；连接层带心跳、自动重连、端口扫描（6605–6609），支持多编辑器实例。需另行获取并构建配套 Node.js MCP 服务器。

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

- 276 个工具覆盖 52 个类别（lite 模式 79 个）
- 场景编辑经 Unity Undo 系统，可 Ctrl+Z 撤销
- WebSocket 心跳与指数退避自动重连，域重载后保持连接
- 支持多编辑器实例并行（端口 6605–6609）

## 适用场景

- 用 Claude/Cursor 对话式管理 Unity 场景与 GameObject
- 让 AI 助手批量修改材质、光照、预制体等编辑器资源
- 通过输入模拟与截图工具辅助游戏测试
- 在 Unity 编辑器内运行 AI 辅助的分析与性能诊断

## 场景标签

 · 领域:游戏开发/开发工具

## 证据(README 行号)

> L3: Unity editor plugin that connects AI assistants (Claude, Cursor, Windsurf, VS Code Copilot) to the Unity editor via 
> L91: AI Assistant  ←—stdio/MCP—→  Node.js MCP Server  ←—WebSocket—→  Unity Editor Plugin (this repo)
> L109: - Node.js 18+ (for the MCP server)

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/unity-mcp-pro-plugin 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-25"]
    y-axis "stars" 80 --> 83
    line [82, 81, 81]
```

2026-11-26 82 → 2026-12-25 81（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b7039cf83d54` · [字段定义](../../DATASET.md)*
