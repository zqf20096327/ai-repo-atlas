# SlassGear/rift-frame

⭐ 121 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/SlassGear/rift-frame) · [官网](https://slassgear.com) · 个人维护 · 中文 README

**给独立游戏开发者的离线像素角色动画生成工坊**

面向 Windows/Linux 的离线优先像素角色动画桌面应用：从角色参考图生成八方向行走/奔跑/独立动作，去背景、像素采样（64×64/128×128/256×256 或 HD 2D 裁切）、调色板统一、复古帧率抽帧，并导出含 Godot 元数据的 sprite sheet。核心机制是无限画布上的节点式生产流程，本地推理走 ComfyUI 或 CUDA 引擎 tela（同套权重），无 NVIDIA GPU 可填 API key 走 External H3 API。桌面端全部功能对应 rift-frame CLI，可由 AI agent 经 Skill 驱动；采用 FSL-1.1-MIT（Fair Source）许可。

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

- 双本地推理引擎（ComfyUI / 原生 CUDA tela）共用同一套本地权重，VRAM 上限可配置至 6 GB
- RT-DETR + SDPose + FunControlNet 从参考视频提取骨骼驱动动作
- 桌面端每个功能都有对应 CLI 命令，附带 Agent Skill 供 AI agent 驱动整条流水线
- 离线包导入与 ModelScope/hf-mirror/Hugging Face 多源断点续传下载（SHA-256 校验）

## 适用场景

- 为独立游戏批量生成角色八方向行走与动作 sprite sheet
- 统一像素美术调色板并做复古帧率抽帧
- 用 AI agent 通过 CLI 自动跑完从参考图到导出的流水线
- 将 HD 2D 素材降采样为标准像素分辨率游戏资产

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L29: **Rift Frame (`SG-01`)** is an **offline-first pixel character animation desktop workshop** for indie game develope
> L48: - **Dual Local Inference Engines, One Set of Weights**: Run standard **ComfyUI** or native CUDA **tela** (configura
> L85: Claude Code, Codex, and other AI coding agents can drive the entire pipeline—from reference PNGs to game-ready spri

## 星数曲线

```mermaid
xychart-beta
    title "SlassGear/rift-frame 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 93 --> 123
    line [95, 97, 103, 104, 115, 117, 121, 121]
```

2026-12-21 95 → 2026-12-29 121（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b10cb20ceb3f` · [字段定义](../../DATASET.md)*
