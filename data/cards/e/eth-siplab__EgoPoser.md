# eth-siplab/EgoPoser

⭐ 65 · Python · 推送 2026-12-20 · [GitHub](https://github.com/eth-siplab/EgoPoser) · [官网](https://siplab.org/projects/EgoPoser) · 组织维护

**从头/手稀疏观测估计全身姿态的研究代码（ECCV 2024）**

EgoPoser 是 ETH 苏黎世 SIPLab 发布的 ECCV 2024 论文官方实现：从头显/眼镜的头部轨迹与视场内的间歇性手部追踪输入，预测全身姿态。关键机制包括视场外手部掩码建模、全局运动分解（空间/时间归一化）、SlowFast 时序模块与体型感知估计；提供在线（仅过去帧）与离线版本，支持仅头部输入与 Aria 眼镜（手部用 WiLoR）。训练/评估依赖 AMASS、HPS、Nymeria 数据集与 SMPL+H 人体模型，Python 3.10 环境经 conda 或 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从头部轨迹或间歇性手部追踪预测全身姿态，含体型感知估计
- 提供在线与离线两版模型，官方报告推理速度超过 600fps
- 支持 Aria 眼镜与 Nymeria 数据集，手部姿态来自 WiLoR
- 提供预训练模型（Google Drive）与自行推理脚本 infer_headonly.py

## 适用场景

- 从 Aria 眼镜记录的头部轨迹生成全身动捕数据
- 在 VR/AR 中驱动 avatar 的全身动画
- 复现论文实验并与其他第一人称姿态估计方法对比

## 场景标签

 · 领域:计算机视觉/人体姿态估计

## 证据(README 行号)

> L11: > Full-body egocentric pose estimation from head and hand poses alone has become an active area of research to powe
> L14: **From egocentric video to full-body motion.** SLAM gives the head pose in every frame. Hand tracking gives the han
> L34: Update: Head-Only Pose Estimation, Offline Evaluation and Aria Support

## 星数曲线

```mermaid
xychart-beta
    title "eth-siplab/EgoPoser 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 61 --> 66
    line [62, 64, 65, 65]
```

2026-12-21 62 → 2026-12-26 65（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `571fe07ce19e` · [字段定义](../../DATASET.md)*
