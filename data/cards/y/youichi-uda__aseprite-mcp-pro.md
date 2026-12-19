# youichi-uda/aseprite-mcp-pro

⭐ 39 · Lua · MIT · 推送 2026-12-16 · [GitHub](https://github.com/youichi-uda/aseprite-mcp-pro) · [官网](https://aseprite-mcp.abyo.net/) · 个人维护

**让 AI 助手通过 MCP 操作 Aseprite 制作像素画**

一个 Aseprite Lua 扩展，通过 Model Context Protocol 将 AI 客户端（如 Claude Code）连接到运行中的 Aseprite 编辑器，AI 可用自然语言创建精灵、绘制像素画、管理图层/动画/调色板并导出资源。工具按 Sprite/Layer/Drawing/Export/Godot 等类别组织。本仓库含免费扩展部分，完整的 MCP 服务器组件需另行获取（标注 coming soon）。架构上经 stdio 运行 Node.js MCP 服务器。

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

- 121 个工具覆盖精灵、图层、动画帧、调色板、导出等操作
- Godot 集成：生成 SpriteFrames .tres、AtlasTexture、TileSet
- 经 stdio/MCP 协议连接 AI 客户端与 Aseprite 编辑器
- 扩展部分免费提供，完整服务器组件待发布

## 适用场景

- 用自然语言让 AI 在 Aseprite 中绘制和编辑像素画
- 为 Godot 项目生成精灵动画与瓦片集资源
- 通过 AI 管理动画帧、标签与调色板

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Aseprite MCP Pro connects AI assistants (Claude, etc.) directly to your running Aseprite editor. The AI can create s
> L33:     ↕ stdio / MCP Protocol

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/aseprite-mcp-pro 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-20 36 → 2026-12-19 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e718f204284e` · [字段定义](../../DATASET.md)*
