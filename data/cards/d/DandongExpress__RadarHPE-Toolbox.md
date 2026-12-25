# DandongExpress/RadarHPE-Toolbox

⭐ 31 · Jupyter Notebook · MIT · 推送 2026-12-24 · [GitHub](https://github.com/DandongExpress/RadarHPE-Toolbox) · [官网](https://dandongexpress.github.io/RadarHPE-Toolbox/) · 个人维护

**为毫米波雷达人体姿态估计研究者提供统一数据、模型与评测工具箱**

将毫米波 FMCW 雷达原始信号处理为 3D 人体姿态的 Python 工具箱：内置教程与真实数据样本、数据集准备脚本（mmRadPose/HuPR/XRF55/MMVR 加载器）、统一接口下发布 PULSE 与 Agile 等预训练模型权重，并提供 MPJPE、PA-MPJPE、MPJVE、AKV 等指标评测。面向新入门者（Colab 笔记本五分钟上手）与需要公平比较方法的科研人员；通过插件 API 接受社区贡献模型与数据加载器。MIT 许可，样本数据为 CC BY-SA 4.0。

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

- 统一接口发布 PULSE（ICML 2026）、Agile（ICME 2026）预训练权重，权重同时托管于 Hugging Face
- 附真实数据样本与逐步教程，从雷达信号到热图、点云、姿态全流程可运行
- 内置 mmRadPose 准备脚本及 HuPR/XRF55/MMVR 数据加载器
- 提供 eval.py 在全测试集上比较多个模型

## 适用场景

- 零基础学习毫米波雷达信号处理与人体姿态估计全链路
- 训练自己的模型并与已发布的 PULSE/Agile 方法公平对比评测
- 在自己的雷达数据上运行预训练模型预测 3D 姿态

## 场景标签

`模型评测` `科研工具` `教程课程` · 领域:评测与运维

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fb526c71fc90` · [字段定义](../../DATASET.md)*
