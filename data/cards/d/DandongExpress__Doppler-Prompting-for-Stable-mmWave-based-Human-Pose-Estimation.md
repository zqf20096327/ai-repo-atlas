# DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation

⭐ 40 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation) · [官网](https://zhengshuntian.github.io/) · 组织维护 · 中文 README

**面向研究者的毫米波雷达 3D 人体姿态估计模型 PULSE 的论文代码**

ICML 2026 论文 PULSE 的官方实现：从毫米波雷达 RAD 张量构造空间与 Doppler 双域 token，经置信门控的局部交叉注意力生成 3D 关节坐标，提供单帧与多帧（K=9）两个模型及预训练权重。仓库支持一键数据准备、测试与训练（python run.py），可作 mmDiff/milliMamba 的即插即用前端融合模块，另提供 RadarHPE-Toolbox 两行加载。MIT 许可，需 NVIDIA GPU（约 6GB）训练，CPU 可测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12M 参数、5.1 ms/帧的轻量模型，含预训练 checkpoint（git clone 自带）
- run.py 一键完成数据准备、建模、加载权重、测试与训练（支持断点续训）
- 可作为 mmDiff 或 milliMamba 的即插即用前端替换
- 提供 Colab 教程与 Hugging Face 权重下载

## 适用场景

- 在 HuPR/XRF55/mmRadPose 数据集上复现毫米波姿态估计结果
- 用自己的雷达数据训练 PULSE 或将其作为现有模型的融合前端
- 通过教程从原始雷达信号入门毫米波人体感知

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # PULSE: Doppler Prompting for Stable mmWave-based Human Pose Estimation
> L17: Millimeter-wave (mmWave) radar enables privacy-preserving, illumination-robust human pose estimation (HPE). Each mm
> L40: 4. **Pose regression** — motion-conditioned spatial tokens are processed by stacked transformer layers and a lightw

## 星数曲线

```mermaid
xychart-beta
    title "DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 37 --> 41
    line [38, 40]
```

2026-12-24 38 → 2026-12-25 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `24e41e106ea4` · [字段定义](../../DATASET.md)*
