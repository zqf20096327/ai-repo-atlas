# MotionXperts/MotionExpert

⭐ 31 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/MotionXperts/MotionExpert) · [官网](https://motionxperts.github.io/) · 组织维护

**基于动作分析生成体育教学指导指令的研究模型（ACL 2025）**

CoachMe 是一篇 ACL 2025 论文的配套代码库，实现一个基于参考动作对比的体育指导指令生成模型。模型读取骨骼关节 3D 坐标序列（22 关节×3 坐标），对比用户动作与标准动作，生成指出动作缺陷与改进建议的自然语言文本。覆盖花样滑冰跳跃（4 种）与拳击（2 种）两个数据集，提供数据增强脚本、预训练（含 HumanML3D）、微调与评测流程，通过 torch.distributed.run 启动分布式训练，支持断点续训。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 22 关节 3D 骨骼坐标序列，生成动作改进的自然语言指导
- 提供花样滑冰与拳击两个数据集及数据增强脚本
- 支持预训练、微调、断点续训与 G-eval 一致性评测
- 使用 VideoAlignment 子模块处理动作对齐分支

## 适用场景

- 对比用户运动动作与标准动作并生成改进指令
- 在花样滑冰/拳击骨架数据上复现论文训练流程
- 基于 HumanML3D 做动作-文本预训练研究

## 场景标签

`模型评测` `微调` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L1: # CoachMe: Decoding Sport Elements with a Reference-Based Coaching Instruction Generation Model (ACL 2025)
> L41: - `coordinates` : `<class 'torch.Tensor'>` shape : `torch.Size([number of frames, 66])`
> L56: ['The back foot is not lifted. The rear hand is not protecting the chin. Not using the strength of the body, only t

## 星数曲线

```mermaid
xychart-beta
    title "MotionXperts/MotionExpert 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-12-11"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-12 30 → 2026-12-11 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `30a7020ef6b3` · [字段定义](../../DATASET.md)*
