# youichi-uda/aseprite-mcp-pro

⭐ 40 · Lua · MIT · 推送 2026-12-27 · [GitHub](https://github.com/youichi-uda/aseprite-mcp-pro) · [官网](https://aseprite-mcp.abyo.net/) · 个人维护

**把 AI 助手接入 Aseprite 的 MCP 工具集：自然语言创作像素画**

通过 Model Context Protocol 将 AI 助手（如 Claude）连接到运行中的 Aseprite 编辑器，用自然语言创建精灵、绘制像素画、管理动画、操作调色板并导出。提供 129 个工具，分 13 类覆盖精灵、图层、帧、Cel、绘图、选区、调色板、标签、切片、瓦片地图、导出、Godot 集成与分析。架构为 AI 客户端经 stdio/MCP 协议连接 Node.js MCP 服务器，再驱动 Aseprite Lua 扩展。注意：本仓库仅含免费的扩展部分，MCP 服务器在付费包中（itch.io $10 / BOOTH ¥1,500），采用专有许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 129 个工具分 13 类，覆盖精灵、图层、动画、调色板、导出等
- 8 个 Godot 集成工具：SpriteFrames .tres、AtlasTexture、TileSet 生成
- 通过 stdio/MCP 协议连接 Claude Code 等 AI 客户端
- 免费扩展（MIT）与付费专有 MCP 服务器分离分发

## 适用场景

- 用自然语言让 AI 在 Aseprite 中创建和绘制像素精灵
- 游戏开发中 AI 生成动画并自动导出到 Godot 项目
- 通过 AI 批量管理调色板、动画标签与瓦片地图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Aseprite MCP Pro connects AI assistants (Claude, etc.) directly to your running Aseprite editor. The AI can create s
> L34: Node.js MCP Server
> L78: MIT (this extension repository). The MCP server in the paid package has its own proprietary license.

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/aseprite-mcp-pro 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-18", "2026-12-28", "2026-12-31"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-12-02 37 → 2026-12-31 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `84e9350f9f99` · [字段定义](../../DATASET.md)*
