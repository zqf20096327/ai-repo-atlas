# eth-siplab/EgoPoser

⭐ 64 · Python · 推送 2026-12-20 · [GitHub](https://github.com/eth-siplab/EgoPoser) · [官网](https://siplab.org/projects/EgoPoser) · 组织维护

**从头/手部稀疏观测预测全身姿态的实时估计模型**

ECCV 2024 论文的官方实现：从头戴设备的头部轨迹与视场内间歇性手部追踪预测全身姿态，采用全局运动分解、视场建模、SlowFast 时序模块与体型感知估计，提供在线（仅过去与当前帧）与离线两种版本，论文报告推理速度超过 600fps。面向计算机视觉与 XR 研究者，支持 AMASS、HPS、Nymeria 数据集训练与测试，提供预训练模型与 head-only 推理脚本，依赖 SMPL/SMPL+H 身体模型。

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

- 支持仅头部轨迹、头部+手部、头部+自我中心视频三种输入配置
- 提供在线与离线模型，在线版仅用过去与当前帧预测
- 支持 Aria 眼镜与 WiLoR 手部追踪的 Nymeria 数据处理流程
- 体型感知估计，可适配不同身材用户

## 适用场景

- 为 VR/AR 头显场景生成免外部动捕的全身姿态
- 在 AMASS/HPS/Nymeria 数据集上复现或对比姿态估计方法
- 只有头部轨迹时离线推断全身动作

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: > Full-body egocentric pose estimation from head and hand poses alone has become an active area of research to powe
> L14: **From egocentric video to full-body motion.** SLAM gives the head pose in every frame. Hand tracking gives the han
> L41: **Try it on your own data.** You only need a head trajectory:

## 星数曲线

```mermaid
xychart-beta
    title "eth-siplab/EgoPoser 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 61 --> 65
    line [62, 64]
```

2026-12-21 62 → 2026-12-22 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `632049ee3ad6` · [字段定义](../../DATASET.md)*
