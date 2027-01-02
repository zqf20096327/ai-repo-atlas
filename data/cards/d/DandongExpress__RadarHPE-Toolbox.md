# DandongExpress/RadarHPE-Toolbox

⭐ 47 · Jupyter Notebook · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DandongExpress/RadarHPE-Toolbox) · [官网](https://dandongexpress.github.io/RadarHPE-Toolbox/) · 组织维护

**mmWave 雷达 3D 人体姿态估计的统一工具箱与教程**

从毫米波雷达原始信号到 3D 人体姿态的统一工具箱：提供分步教程（含真实数据与 Colab notebook）、数据集准备（mmRadPose 及自定义 loader）、统一接口的模型库（PULSE、Agile、RadarFieldKit 等，权重可下载）、MPJPE/PA-MPJPE/MPJVE/AKV 等评估指标，以及插件 API 供社区贡献新模型与数据 loader。面向新手（信号路径学习）、研究者（公平对比基准）与希望部署雷达感知的开发者（配套 RadarFieldKit）。无需 GPU 即可运行示例。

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

- 统一接口接入多个已发布权重的姿态估计模型（PULSE/Agile/RadarFieldKit）
- 从原始雷达到热图、点云、姿态的完整教程与 Colab notebook
- mmRadPose 数据集一键准备，含 VideoRadarSim 视频转模拟雷达数据
- 插件 API 支持社区贡献模型与数据 loader，形成共享 model zoo

## 适用场景

- 按教程从零学习毫米波雷达人体感知的信号处理与模型训练流程
- 在同一数据划分与指标下对比多个雷达姿态估计方法
- 用 VideoRadarSim 在无雷达硬件条件下生成训练数据
- 为低功耗设备（如 Raspberry Pi）的逐帧延迟需求评估模型

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: RadarHPE-Toolbox takes you from the raw signal of a **millimetre-wave (mmWave) radar** to a **3D human pose**. Newco
> L64: poses = radarhpe.predict(model, sample)                     # (predicted, true) for every recording
> L109: **RadarHPE-Toolbox exists to close that gap:** one package for fundamentals → datasets → models → metrics, with a 

## 星数曲线

```mermaid
xychart-beta
    title "DandongExpress/RadarHPE-Toolbox 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 45
    line [31, 32, 40, 44, 44]
```

2026-12-24 31 → 2027-01-02 44（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6fd8175dc561` · [字段定义](../../DATASET.md)*
