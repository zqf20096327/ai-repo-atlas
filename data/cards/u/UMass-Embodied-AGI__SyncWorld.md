# UMass-Embodied-AGI/SyncWorld

⭐ 33 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/UMass-Embodied-AGI/SyncWorld) · [官网](https://umass-embodied-agi.github.io/SyncWorld/) · 组织维护

**研究代码库：视觉校准使世界模型成为零样本模拟器**

NeurIPS 论文 SyncWorld 的训练与评估代码库：模型读取一段视觉校准片段（成对帧与动作）作为提示，在推理时推断特定环境的动作-视觉映射，无需额外训练即可在未见环境中做视频预测，作为零样本模拟器使用。包含全回合视频预测评估（PSNR/SSIM/LPIPS）、RoboLab(Isaac Sim) 闭环评估（世界模型为 LLM 机器人策略预览候选动作）及 FSDP 分布式训练器。派生自 NVIDIA Cosmos-Framework，以 Cosmos3-Nano 公开检查点为起点训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视觉校准片段作为上下文提示，单检查点零样本模拟未见环境
- 全回合视频预测评估，输出 PSNR/SSIM/LPIPS 指标与逐回合 CSV/JSON
- RoboLab 闭环评估：为 LLM 机器人策略预览候选动作块的视频
- FSDP 分布式训练器与 TOML 配方，基于 Cosmos3-Nano 检查点训练

## 适用场景

- 在新机器人环境中零样本生成动作条件视频预测
- 评估世界模型对机器人策略的闭环增益
- 基于校准上下文训练/微调世界模型

## 场景标签

`视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L1: # SyncWorld: Visual Calibration Enables World Models as Zero-Shot Simulators
> L29: demonstration rather than baked into the weights, so a single checkpoint acts as a **zero-shot
> L35: - **Evaluation** — full-episode video prediction scored with PSNR / SSIM / LPIPS,

## 星数曲线

```mermaid
xychart-beta
    title "UMass-Embodied-AGI/SyncWorld 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22"]
    y-axis "stars" 25 --> 34
    line [26, 29, 30, 31, 32, 33, 33]
```

2026-11-23 26 → 2026-12-22 33（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9808ef5b660b` · [字段定义](../../DATASET.md)*
