# youichi-uda/aseprite-mcp-pro

⭐ 39 · Lua · MIT · 推送 2026-12-16 · [GitHub](https://github.com/youichi-uda/aseprite-mcp-pro) · [官网](https://aseprite-mcp.abyo.net/) · 个人维护 · 中文 README

**通过 MCP 让 AI 助手操控 Aseprite 像素画编辑器**

由 Aseprite Lua 扩展与 Node.js MCP 服务器组成：将 AI 助手（Claude 等）接入运行中的 Aseprite，通过 129 个工具以自然语言创建精灵、绘制像素画、管理图层/动画帧/调色板/标签，并导出 PNG、精灵表、GIF；含 Godot 集成工具可生成 SpriteFrames .tres、AtlasTexture 与 TileSet 资源。仓库免费提供扩展部分，完整包（含服务器）在 itch.io 与 BOOTH 付费获取。测试环境为 Windows 11 与 Aseprite 1.3.18.6，Linux 已测 1.3.2，macOS 未测试。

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

- 129 个 MCP 工具覆盖精灵、图层、帧、调色板、导出等 12 类操作
- Godot 集成：生成 SpriteFrames .tres、AtlasTexture、TileSet
- 通过 stdio/MCP 协议连接 AI 客户端与 Node.js 服务器
- 提供 Godot MCP Pro、Tiled MCP Pro 等相关项目

## 适用场景

- 用自然语言让 AI 在 Aseprite 中绘制和修改像素画
- AI 生成精灵表并直接导入 Godot 项目
- 批量管理动画帧、标签与调色板

## 场景标签

 · 领域:游戏开发/创意工具集成

## 证据(README 行号)

> L9: Aseprite MCP Pro connects AI assistants (Claude, etc.) directly to your running Aseprite editor. The AI can create s
> L33:     ↕ stdio / MCP Protocol

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/aseprite-mcp-pro 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-10", "2026-12-18", "2026-12-22"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-23 36 → 2026-12-22 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c21d5ee52a39` · [字段定义](../../DATASET.md)*
