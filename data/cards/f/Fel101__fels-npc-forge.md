# Fel101/fels-npc-forge

⭐ 4 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Fel101/fels-npc-forge) · [官网](https://fel101.github.io/#npc-forge) · 个人维护

**本地游戏 NPC 角色生成器：从一句话到立绘、行走图、3D 模型与语音**

运行在自己 PC 上的游戏角色生成工具：掷骰、一句话描述或导入角色名单后，生成含性格与传记的数据表、17 种画风立绘与表情、透明全身精灵图、四方向行走循环、Godot 4/RPG Maker MZ 像素游戏包、绑定骨骼含 85 段动画的 3D 模型，以及 JSON/Ink/Yarn 格式对话包和聊天应用角色卡。文本数据部分无需显卡；图像、动画与 3D 依赖本机 ComfyUI 中运行的开放模型，显存约 8–32 GB 分档决定可用模型。提供 MCP 服务器与 HTTP API 供 AI agent 和脚本调用，Windows 提供安装包，也可源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次生成数据表、立绘、表情、行走循环、像素游戏包与 3D 模型，导出适配 Godot 4、Unity、Aseprite
- 按显卡显存 8/12/16/24/32 GB 分档选择模型，图像与 3D 经本机 ComfyUI 运行，无云服务
- 每个生成物标注所用模型的许可等级（可商用/有条件/未明/非商用），并内置 AI 生成标记
- 提供 MCP 服务器与 HTTP API，Claude Code 等 MCP 客户端与游戏脚本可编程调用

## 适用场景

- 为独立游戏批量生成 NPC 的立绘、行走图与对话内容
- 把角色卡导入 Godot/Unity 工作流或聊天应用
- 在离线本地环境下用开放模型生成 3D 角色与动画素材

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: Characters for your game, made on your own PC. Roll a character, describe one in a sentence, or import a cast list, 
> L12: the pictures, animation and 3D models are drawn by models running in your own ComfyUI. There is no cloud and nothin
> L54: agents need no graphics card. Pictures, animation and 3D models need a graphics card and

## 星数曲线

```mermaid
xychart-beta
    title "Fel101/fels-npc-forge 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-25 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `93a0640fe81c` · [字段定义](../../DATASET.md)*
