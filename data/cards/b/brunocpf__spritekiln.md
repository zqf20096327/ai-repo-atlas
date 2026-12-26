# brunocpf/spritekiln

⭐ 85 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/brunocpf/spritekiln) · 个人维护

**ComfyUI 节点包：本地免费生成 2D 游戏像素/HD 美术资产**

面向 ComfyUI 的节点包，附带 30 个预制工作流和可选浏览器界面，本地生成 2D 游戏美术：像素与 HD 精灵、旋转、动画、spritesheet、tileset、绑定部件和法线贴图，输出带透明的逐像素 PNG。AI 工作流按需下载模型，其中 4 个工作流（像素化、导出、调色、法线贴图）不依赖 AI 模型。作者在 Apple M5 Pro 48GB 上端到端开发运行，NVIDIA 卡未测试；旋转与快动作常需换 seed 或手工修像素。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个工作流覆盖文生精灵、编辑、inpaint、旋转、动画、tileset、绑定部件、法线贴图
- 像素完美管线：去背景、对齐真实像素网格、调色板缩减/锁定、可选描边
- 4 个无 AI 工作流（修复假像素、导出 GIF/Aseprite JSON、调色、法线贴图）
- 绑定部件工作流输出 Spine/DragonBones/Godot Skeleton2D 可用的分层 PNG 与 parts.json

## 适用场景

- 为独立游戏本地批量生成像素风角色、怪物与道具
- 从文本描述生成精灵动画与 8 方向 spritesheet
- 为 2D 游戏角色生成 Spine/Godot 用的绑定部件图层
- 为 Godot/Unity/Unreal 的 2D 光照生成法线贴图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Make 2D game art on your own computer, free, with ComfyUI.** Sprites, rotations, animations, spritesheets,
> L12: It is a node pack plus 30 ready-made workflows, with an optional browser app on top. It covers much of what hosted
> L96: Every AI output goes through the same **pixel-perfect pipeline**: background removal, snapping to a true pixel

## 星数曲线

```mermaid
xychart-beta
    title "brunocpf/spritekiln 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 22 --> 90
    line [27, 29, 30, 36, 42, 45, 47, 53, 55, 60, 61, 63, 64, 65, 69, 70, 71, 74, 75, 76, 77, 80, 82, 83, 85]
```

2026-11-27 27 → 2026-12-26 85（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bfd598858360` · [字段定义](../../DATASET.md)*
