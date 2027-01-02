# DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation

⭐ 41 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation) · [官网](https://zhengshuntian.github.io/) · 组织维护

**ICML 2026 毫米波雷达人体姿态估计模型 PULSE 的论文代码**

PULSE 将毫米波雷达 RAD 张量中的多普勒信息作为带置信度门控的运动提示，经局部交叉注意力调节空间特征，由 transformer 与 MLP 头回归 3D 关节坐标，含单帧（1F）与多帧（KF，K=9）两种模型，每个 12.4M 参数。仓库提供完整代码与预训练权重，附 mmRadpose 数据集（Zenodo 下载、动捕 3D 标签）上的一键测试与训练脚本，亦可经 RadarHPE-Toolbox 两行加载推理；测试可在 CPU 上运行（较慢）。面向从事雷达感知研究的科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 置信度门控 + 局部交叉注意力的多普勒提示机制
- 12.4M 参数、每帧 5.1 ms 的轻量模型，含预训练权重
- run.py 一键完成数据准备、加载权重、测试与训练
- 可作为即插即用前端替换 mmDiff/milliMamba 的融合模块

## 适用场景

- 在 mmRadpose 数据集上复现论文的姿态估计结果
- 在自己的毫米波雷达数据上训练或微调 PULSE
- 通过 RadarHPE-Toolbox 两行加载模型做推理
- 作为即插即用模块改进已有雷达姿态估计模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # PULSE: Doppler Prompting for Stable mmWave-based Human Pose Estimation
> L19: **PULSE** (Prompting Using Local Spectral Estimates) reconceptualises Doppler as a *screened motion prompt* rather 
> L61: - Python >= 3.9, PyTorch >= 2.4 (tested with Python 3.11 and PyTorch 2.14)

## 星数曲线

```mermaid
xychart-beta
    title "DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 37 --> 42
    line [38, 40, 41, 41]
```

2026-12-24 38 → 2027-01-02 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `3d04fb4a8dee` · [字段定义](../../DATASET.md)*
