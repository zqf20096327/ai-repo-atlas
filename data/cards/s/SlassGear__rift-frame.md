# SlassGear/rift-frame

⭐ 148 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/SlassGear/rift-frame) · [官网](https://slassgear.com) · 组织维护 · 中文 README

**面向独立游戏开发者的离线像素角色动画生成工坊**

Windows/Linux 桌面应用（Electron + Python），从角色参考图生成八方向行走/跑步/独立动作，提供抠图、像素采样（64/128/256）、调色板统一、复古帧率抽帧与游戏可用 sprite sheet 导出（含 Godot 元数据）。本地推理支持 ComfyUI 或原生 CUDA 引擎 tela，共享同一套权重（约 50 GB，最低 6 GB VRAM）；无 NVIDIA GPU 时可用 MiniMax/ModelScope 付费 API。所有功能均有对应 CLI 命令，并捆绑 Agent Skill 供 Claude Code 等 agent 驱动。FSL-1.1-MIT 许可，个人与商业使用免费（有限制条款）。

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

- 八方向动作生成与无限生产画布（节点化工作流）
- 双本地推理引擎（ComfyUI / CUDA tela）共用一套权重，最低 6 GB VRAM
- 桌面全部功能均有对应 rift-frame CLI 命令，并附 Agent Skill
- 导出 sprite sheet、PNG 序列、WebP、character.json 与 SHA256 校验

## 适用场景

- 为独立游戏生成八方向角色行走与动作 sprite sheet
- 从参考视频提取骨骼驱动角色动作
- 无 GPU 时通过 API key 生成角色动画
- 用 AI agent 通过 CLI 批量处理与导出像素动画

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L29: **Rift Frame (`SG-01`)** is an **offline-first pixel character animation desktop workshop** for indie game develope
> L48: - **Dual Local Inference Engines, One Set of Weights**: Run standard **ComfyUI** or native CUDA **tela** (configura
> L83: ## Drive Rift Frame with AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "SlassGear/rift-frame 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 90 --> 153
    line [95, 97, 103, 104, 115, 117, 121, 143, 148, 148]
```

2026-12-21 95 → 2027-01-02 148（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `62647bbf6fe8` · [字段定义](../../DATASET.md)*
