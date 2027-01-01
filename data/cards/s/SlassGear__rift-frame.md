# SlassGear/rift-frame

⭐ 148 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/SlassGear/rift-frame) · [官网](https://slassgear.com) · 个人维护 · 中文 README

**给独立游戏开发者的离线像素角色动画工坊**

面向 Windows/Linux 的离线优先桌面像素角色动画工坊（原 H3 Character Studio），在无限画布上完成角色参考整理、八方向行走/奔跑/动作生成、去背景、真像素采样（64/128/256 或 HD 2D 裁切）、调色板统一、复古节奏抽帧，并导出含 Godot 友好元数据的 sprite sheet。生成走双本地推理引擎（ComfyUI 或原生 CUDA tela，共享同一套权重），无 NVIDIA GPU 时可用付费外部 API。桌面功能均对应 rift-frame CLI 命令，附带 Agent Skill 供 AI 编码代理驱动。许可为 FSL-1.1-MIT（source-available），动生成依赖 MiniMax H3 并受其区域与收入限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双本地推理引擎（ComfyUI / 原生 CUDA tela），共享同一套权重，VRAM 上限可配置至 6 GB
- 参考视频动作控制（RT-DETR + SDPose + FunControlNet / Ref2VA）与 De-Smear 半速处理
- 真像素采样、纯 NumPy 调色板量化与复古节奏抽帧，导出 Godot 友好元数据
- 每个桌面功能对应 rift-frame CLI 命令，提供 Agent Skill 供 Claude Code/Codex 等驱动

## 适用场景

- 为独立游戏批量生成八方向行走与动作的像素 sprite sheet
- 无 GPU 时通过外部 API 完成角色动画生成
- 离线处理示例工程、统一调色板并导出游戏资产
- 让 AI 编码代理通过 CLI 驱动从参考图到 sprite sheet 的全流程

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L29: **Rift Frame (`SG-01`)** is an **offline-first pixel character animation desktop workshop** for indie game develope
> L48: - **Dual Local Inference Engines, One Set of Weights**: Run standard **ComfyUI** or native CUDA **tela** (configura
> L85: Claude Code, Codex, and other AI coding agents can drive the entire pipeline—from reference PNGs to game-ready spri

## 星数曲线

```mermaid
xychart-beta
    title "SlassGear/rift-frame 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 90 --> 153
    line [95, 97, 103, 104, 115, 117, 121, 143, 148]
```

2026-12-21 95 → 2027-01-01 148（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e162c8a5dfba` · [字段定义](../../DATASET.md)*
