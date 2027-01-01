# brunocpf/spritekiln

⭐ 97 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/brunocpf/spritekiln) · 个人维护

**本地免费 2D 游戏美术生成：ComfyUI 节点包+40 工作流**

面向 ComfyUI 的节点包，附 40 个预制工作流与可选浏览器应用，用于在本机生成像素与 HD 2D 游戏美术：文生精灵、图像编辑/重绘、4/8 方向旋转、动作动画、spritesheet、无缝瓦片与 autotile、装备分层（paper doll）、rig 部件切分和法线贴图。输出经像素级管线处理（去背景、网格对齐、调色板缩减）得到真 1:1 透明 PNG。四个工作流不需 AI 模型；AI 工作流按需用脚本下载模型。开发验证于 Apple M5 Pro 48 GB，NVIDIA 卡未测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40 个预制工作流覆盖文生精灵、旋转、动画、spritesheet、瓦片与法线贴图
- 像素级输出管线：去背景、网格对齐、调色板缩减，产出真 1px 透明 PNG
- 41 种风格预设（8-bit 至 HD-2D），可自定义任意画幅
- rig 部件工作流输出对齐 PNG、parts.json 并可导入 Spine/DragonBones/Godot

## 适用场景

- 为独立游戏生成像素风角色、动画与瓦片集
- 为 2D 光照系统批量生成精灵法线贴图
- 准备可导入 Spine/Godot 的切分 rig 部件
- 将已有像素图重上色、放大或导出为 GIF/Aseprite JSON

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Make 2D game art on your own computer, free, with ComfyUI.** Sprites, rotations, animations, spritesheets,
> L12: It is a node pack plus 40 ready-made workflows, with an optional browser app on top. It covers much of what hosted

## 星数曲线

```mermaid
xychart-beta
    title "brunocpf/spritekiln 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 30 --> 103
    line [36, 42, 45, 47, 53, 55, 60, 61, 63, 64, 65, 69, 70, 71, 74, 75, 76, 77, 80, 82, 83, 85, 86, 87, 95, 97]
```

2026-12-02 36 → 2027-01-01 97（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e1b4fedeaf71` · [字段定义](../../DATASET.md)*
