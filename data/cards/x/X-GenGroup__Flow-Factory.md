# X-GenGroup/Flow-Factory

⭐ 781 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/X-GenGroup/Flow-Factory) · 组织维护 · 中文 README

**扩散与流匹配模型统一微调框架，整合在线 RL 与离线微调**

面向扩散/流匹配模型的统一微调框架，通过一个配置界面选择模型、目标函数与训练方法，覆盖图像、图像编辑、视频与音视频联合模型。注册 22 种训练算法（SFT、DPO、GRPO、ReFL、蒸馏等）与 19 类模型适配器，支持 LoRA/全量权重微调、DDP/DeepSpeed ZeRO-2/FSDP2 后端及 TP/SP/CP 并行布局。模型与算法在框架接口层解耦，提供异步奖励与优化重叠、固定拓扑断点续训。需 Python 3.11+ 与 PyTorch 2.11+，README 明确并非所有组合均已实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 种注册训练算法与 19 个模型适配器，模型与算法接口解耦
- 支持 DDP/DeepSpeed ZeRO-2/FSDP2 后端与 TP/SP/CP 并行组合
- 覆盖 LoRA 与全量权重微调，含异步奖励与断点续训
- ff-prompt-enhance 支持训练前用模型的 prompt enhancer 改写数据集提示词

## 适用场景

- 对 FLUX、Qwen-Image、Wan 等模型做 GRPO 在线强化学习微调
- 用 SFT/离线 DPO 在自备偏好对或演示数据上微调扩散模型
- 多 GPU 环境下按 TP/SP/CP 布局训练大尺寸视频生成模型
- 用 LoRA 快速实验不同训练算法与模型组合

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5:  Unified Online RL and Offline Fine-Tuning for Diffusion and Flow-Matching Models
> L172: Models and algorithms are decoupled at the framework interface. Browse selected recipes in
> L9: Train image, editing, video and joint audio-video models through one configuration interface.

## 星数曲线

```mermaid
xychart-beta
    title "X-GenGroup/Flow-Factory 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 758 --> 784
    line [760, 761, 763, 766, 769, 770, 773, 775, 776, 777, 778, 780, 782, 782]
```

2026-12-03 760 → 2027-01-02 782（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `21b32a47be14` · [字段定义](../../DATASET.md)*
