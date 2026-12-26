# SlassGear/rift-frame

⭐ 117 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/SlassGear/rift-frame) · [官网](https://slassgear.com) · 个人维护 · 中文 README

**给独立游戏开发者的离线像素角色动画工坊，生成八方向精灵图**

面向 Windows/Linux 的离线优先像素角色动画桌面工坊（Electron + CLI）：从角色参考图生成八方向行走/奔跑/独立动作，去背景、真像素采样（64/128/256 或 HD 2D 裁切）、调色板统一、复古帧率抽帧，导出带 Godot 元数据的精灵图。推理走 ComfyUI 或原生 CUDA 引擎 tela，同一套本地权重；无 NVIDIA GPU 可用外部 H3 API。全部桌面功能对应 CLI 命令，附 Agent Skill 供 Claude Code 等编码代理驱动。许可证为 FSL-1.1-MIT（source-available），动效生成受 MiniMax H3 社区许可地域与营收限制。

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

- 双本地推理引擎（ComfyUI / tela）共用一套权重，VRAM 可限至 6 GB
- 参考视频骨骼提取与动作驱动（RT-DETR + SDPose + FunControlNet）
- 内置五个零 GPU 离线样本，桌面功能均有对应 CLI 命令
- 附 Agent Skill，可由 Claude Code/Codex 等代理驱动整条流水线

## 适用场景

- 为独立游戏批量生成八方向行走/奔跑精灵图并导出 Godot 元数据
- 无 GPU 环境用离线样本做去背景、调色板与抽帧处理
- 让 AI 编码代理通过 CLI 完成从参考图到精灵表的批量流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L29: **Rift Frame (`SG-01`)** is an **offline-first pixel character animation desktop workshop** for indie game develope
> L48: - **Dual Local Inference Engines, One Set of Weights**: Run standard **ComfyUI** or native CUDA **tela** (configura
> L85: Claude Code, Codex, and other AI coding agents can drive the entire pipeline—from reference PNGs to game-ready spri

## 星数曲线

```mermaid
xychart-beta
    title "SlassGear/rift-frame 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 93 --> 117
    line [95, 97, 103, 104, 115]
```

2026-12-21 95 → 2026-12-26 115（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `27211e4c729a` · [字段定义](../../DATASET.md)*
