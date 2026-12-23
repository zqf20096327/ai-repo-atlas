# Admire-ljb/VoLN-UAV

⭐ 67 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Admire-ljb/VoLN-UAV) · 个人维护 · 中文 README

**面向科研的纯视觉无人机长时程导航基准与 MLLM 智能体训练/评测代码**

ICLR 2027 论文 VoLN 的官方复现仓库：提供 VoLN-MLLM 两阶段训练（DINOv3→CLIP 视觉对齐 adapter + Vicuna-7B LoRA 轨迹规划器）、三个视觉目标导航基线的适配训练、AirSim 闭环评测与 No-Align/No-LoRA/CLIP-Input 消融实验，报告 NE/SR/OSR/nDTW/SPL 等指标。覆盖 7,210 episodes（论文规模），当前首批发布 1,786 episodes，导航数据集与仿真环境单独发布。面向具身智能/机器人导航研究者，conda/pip 安装，在线评测需另跑 Unreal/AirSim 场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VoLN-MLLM：冻结 DINOv3+CLIP 对齐 adapter 与 Vicuna-7B LoRA 规划器的两阶段训练
- AirSim 闭环基准评测，含 NE/SR/OSR/nDTW/SPL/CT/EER 指标
- 三个 VoLN 适配基线（Seq2Seq-VG/CMA-VG/LAG-VG）与三项消融实验
- 实验结果与论文数字的机器可读一致性核对工具

## 适用场景

- 复现论文中的无人机视觉语言导航实验结果
- 在 AirSim 仿真中评测自己的导航策略
- 基于发布的 episodes 数据训练视觉-语义对齐或轨迹规划模块

## 场景标签

`模型评测` `科研工具` `多模态` `微调` · 领域:评测与运维

## 证据(README 行号)

> L3: # [ICLR 2027] VoLN: Vision-Only Long-Horizon Navigation—Paradigm, Benchmark, and Method
> L59: 1. **Visual-semantic alignment.** A lightweight adapter maps frozen DINOv3 ViT-B/16 features into the frozen CLIP V
> L60: 2. **Trajectory planning.** A frozen Vicuna-7B-v1.5 backbone jointly encodes aligned observation history, three ter

## 星数曲线

```mermaid
xychart-beta
    title "Admire-ljb/VoLN-UAV 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-09", "2026-12-23"]
    y-axis "stars" 47 --> 68
    line [48, 66, 67, 67]
```

2026-11-24 48 → 2026-12-23 67（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e0f84542f95f` · [字段定义](../../DATASET.md)*
