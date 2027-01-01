# DandongExpress/RadarHPE-Toolbox

⭐ 44 · Jupyter Notebook · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DandongExpress/RadarHPE-Toolbox) · [官网](https://dandongexpress.github.io/RadarHPE-Toolbox/) · 个人维护

**毫米波雷达 3D 人体姿态估计的一体化教程工具箱**

将毫米波 FMCW 雷达原始信号到 3D 人体姿态的完整流程封装为单个 Python 包：包含信号处理基础（距离/速度图、CFAR 点云）、数据集准备（mmRadPose 及 HuPR/XRF55/MMVR 转换加载器）、统一接口的模型库（PULSE、Agile、simple_cnn，权重发布于 Hugging Face）、MPJPE/PA-MPJPE 等评测指标与插件 API。新手可按教程分步学习，研究者可公平对比方法；Colab 可免安装运行，本地仅需 Python 3.9+，无需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口加载已发布权重的 PULSE/Agile 模型并直接预测姿态
- 内置真实录制样本数据，三个示例命令逐步生成热图/点云/姿态动画
- mmRadPose 完整数据集一条命令准备，另含 HuPR/XRF55/MMVR 加载器
- VideoRadarSim 可从视频生成模拟雷达数据，无需真实雷达设备

## 适用场景

- 从零学习毫米波雷达信号处理到姿态估计的完整链路
- 在自己的数据上训练并与其他雷达姿态估计方法公平对比
- 无雷达硬件时用视频模拟数据开发人体感知算法

## 场景标签

`教程课程` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: RadarHPE-Toolbox takes you from the raw signal of a **millimetre-wave (mmWave) radar** to a **3D human pose**. Newco
> L63: poses = radarhpe.predict(model, sample)                     # (predicted, true) for every recording
> L107: **RadarHPE-Toolbox exists to close that gap:** one package for fundamentals → datasets → models → metrics, with a 

## 星数曲线

```mermaid
xychart-beta
    title "DandongExpress/RadarHPE-Toolbox 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 30 --> 45
    line [31, 32, 40, 44]
```

2026-12-24 31 → 2027-01-01 44（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5787f7a0e9d5` · [字段定义](../../DATASET.md)*
