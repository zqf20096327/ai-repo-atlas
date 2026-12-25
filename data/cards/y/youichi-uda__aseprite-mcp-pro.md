# youichi-uda/aseprite-mcp-pro

⭐ 39 · Lua · MIT · 推送 2026-12-24 · [GitHub](https://github.com/youichi-uda/aseprite-mcp-pro) · [官网](https://aseprite-mcp.abyo.net/) · 个人维护 · 中文 README

**通过 MCP 把 AI 助手接入 Aseprite 的像素画工具集**

以 Aseprite Lua 扩展形式提供的 MCP 工具集，将运行中的 Aseprite 编辑器与 AI 助手（如 Claude）经 stdio/MCP 协议连接，AI 可通过自然语言创建精灵、绘制像素画、管理图层与动画调色板并导出游戏资源。共 129 个工具，分为精灵、图层、帧、绘制、调色板、切片、瓦片地图、导出、Godot 集成等 13 类。仓库含免费扩展；完整功能需另购含 MCP 服务器（Node.js）的付费包。测试覆盖 Windows 与部分 Linux，macOS 未测试。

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

- 129 个工具覆盖精灵、图层、动画、调色板、导出等 13 类操作
- Godot 集成：导出 SpriteFrames .tres、AtlasTexture 与 TileSet
- 经 stdio/MCP 协议连接 AI 客户端与运行中的 Aseprite
- 扩展本体 MIT 许可，仓库直接提供安装目录说明

## 适用场景

- 在 Aseprite 中用自然语言驱动 AI 绘制像素精灵
- 批量管理动画帧、标签与调色板并导出精灵表/GIF
- AI 生成精灵后自动导出资源并导入 Godot 项目

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: AI-powered pixel art creation with Aseprite via the Model Context Protocol.
> L9: Aseprite MCP Pro connects AI assistants (Claude, etc.) directly to your running Aseprite editor. The AI can create s
> L34: Node.js MCP Server

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/aseprite-mcp-pro 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-10", "2026-12-18", "2026-12-25"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-26 36 → 2026-12-25 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `684bfadc3ddd` · [字段定义](../../DATASET.md)*
