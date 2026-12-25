# DandongExpress/RadarHPE-Toolbox

⭐ 31 · Jupyter Notebook · MIT · 推送 2026-12-24 · [GitHub](https://github.com/DandongExpress/RadarHPE-Toolbox) · [官网](https://dandongexpress.github.io/RadarHPE-Toolbox/) · 个人维护

**给新手与研究者的毫米波雷达人体姿态估计工具箱**

统一入口的毫米波 FMCW 雷达 3D 人体姿态估计工具箱：覆盖雷达信号→热图→点云→姿态预测的完整信号链，提供分步教程、mmRadPose 等数据集加载器、统一指标（MPJPE/PA-MPJPE/MPJVE/AKV）与已发布模型（PULSE、Agile），并开放插件 API 供社区贡献模型构成共享模型库。附 Colab 笔记本可免安装运行，本机仅需 Python 3.9+、无 GPU 要求。面向雷达人体感知的新手与需要公平比较方法的研究者。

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

- 从原始雷达信号到 3D 人体姿态的完整教程路径（含真实数据）
- 统一接口下发布 PULSE 与 Agile 预训练权重（Hugging Face 提供）
- 内置 mmRadPose 样例及 HuPR/XRF55/MMVR 数据加载器
- 插件 API 支持社区向模型库贡献论文方法

## 适用场景

- 零基础学习毫米波雷达人体感知的信号处理与建模流程
- 在自己的数据上训练并评估雷达姿态估计模型
- 在同一测试集上公平比较不同论文的雷达 HPE 方法
- 研究隐私保护、穿墙、无光照依赖的人体感知方案

## 场景标签

`教程课程` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L7: RadarHPE-Toolbox takes you from the raw signal of a **millimetre-wave (mmWave) radar** to a **3D human pose**. Newco
> L63: poses = radarhpe.predict(model, sample)                     # (predicted, true) for every recording
> L105: **RadarHPE-Toolbox exists to close that gap:** one package for fundamentals → datasets → models → metrics, with a 

## 星数曲线

```mermaid
xychart-beta
    title "DandongExpress/RadarHPE-Toolbox 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-24 31 → 2026-12-25 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9593758d5f52` · [字段定义](../../DATASET.md)*
