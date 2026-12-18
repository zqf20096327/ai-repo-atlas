# diivi/aseprite-mcp

⭐ 1,207 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/diivi/aseprite-mcp) · 个人维护

**让 AI 助手控制 Aseprite 制作像素画的 MCP 服务器**

Python 编写的 MCP 服务器，通过 123 个工具、18 个类别向 AI 助手暴露 Aseprite 的完整 API：画布/图层/帧管理、像素与矢量图形绘制、文本渲染（服务器端栅格化位图与 TrueType 字体）、调色板预设与量化、缓动补间动画、洋葱皮渲染与帧差分析、PNG/GIF/精灵表导出，并保留原始 Lua 逃生口覆盖未列举的功能。工具集面向让 LLM 产出像素画设计，示例由 Claude 模型驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 123 个工具覆盖 18 个类别，含原始 Lua 逃生口
- 文本绘制在服务器端栅格化，支持位图精灵表与 TrueType 字体
- 动画工具含缓动补间、正弦振荡与 onion-skin 批量渲染
- 提供 AI 可见的精灵预览、帧差分与 lint 检查

## 适用场景

- 让 AI 助手在 Aseprite 中绘制像素画与动画精灵
- 为游戏开发生成带标签帧的角色动画
- 用 retro 调色板预设做颜色量化与阴影渐变

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A Python MCP server that gives AI assistants full control over Aseprite for creating pixel art and animated sprites.
> L5: **123 tools across 18 categories** — canvas, drawing, layers, animation, palettes, effects, slices, tilemaps, export

## 星数曲线

```mermaid
xychart-beta
    title "diivi/aseprite-mcp 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1009 --> 1225
    line [1027, 1032, 1034, 1039, 1044, 1048, 1058, 1066, 1071, 1074, 1079, 1085, 1093, 1100, 1111, 1118, 1130, 1138, 1147, 1152, 1157, 1168, 1175, 1181, 1194, 1207]
```

2026-11-19 1,027 → 2026-12-18 1,207（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `ffa4406416da` · [字段定义](../../DATASET.md)*
