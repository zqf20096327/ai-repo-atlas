# VANdexj/OmniRisk

⭐ 66 · C++ · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/VANdexj/OmniRisk) · [官网](https://arxiv.org/abs/2609.18191) · 组织维护

**四旋翼动态避障的轨迹风险评估模型：一次前向为全部机动打分**

面向敏捷四旋翼的轨迹风险学习框架：将轨迹风险评估移至离线训练，机载端单次前向即可对周围全部候选机动打分，使规划成本不随障碍数量增长。仓库包含网络与训练代码、ROS 规划节点、CUDA LiDAR/深度仿真器与数据生成器、SO(3) 控制器仿真，以及含 FAST-LIO、M-detector、px4ctrl 的机载部署栈；提供 x86 仿真与 Jetson 部署镜像、TensorRT 加速转换脚本和预训练权重。README 列出实测：Jetson Orin NX 上 20 ms 网络推理，室内 150 次零样本试飞成功率 90.7%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次前向为 36 个候选机动打分，规划成本不随障碍数增长
- 提供仿真（x86）与部署（Jetson）Docker 镜像及一键安装脚本
- TensorRT 转换脚本与预训练权重（epoch60.pth）
- 零样本真机部署，无需真机微调

## 适用场景

- 为四旋翼在抛掷物等动态障碍下的避障规划接入学习型风险评分
- 在 Jetson 机载平台上部署低延迟规划推理
- 生成无人机动态避障仿真数据集并训练模型

## 场景标签

`模型训练` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L22: OmniRisk moves trajectory-risk evaluation **offline**. Onboard, one forward pass scores every candidate
> L99: OmniRisk/     learning-based planner: network, training and the ROS planning node
> L141: python train.py                             # → saved/run_<n>/epoch<k>.pth

## 星数曲线

```mermaid
xychart-beta
    title "VANdexj/OmniRisk 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-29"]
    y-axis "stars" 52 --> 67
    line [55, 56, 55, 57, 58, 53, 60, 61, 62, 63, 64, 65, 66]
```

2026-10-27 55 → 2026-11-29 66（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9d0389c170bf` · [字段定义](../../DATASET.md)*
