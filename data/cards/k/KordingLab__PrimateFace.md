# KordingLab/PrimateFace

⭐ 17 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/KordingLab/PrimateFace) · [官网](https://kordinglab.com/PrimateFace/) · 组织维护

**灵长类面部自动分析工具包：检测、68点关键点与属级分类**

面向神经行为学/灵长类学研究者，提供含 240,241 张真实图像、覆盖 69 个灵长类属的数据集与 MIT/Apache-2.0/BSD-3-Clause 许可的预训练模型。Python API 一行调用即可输出人脸框、68 点面部关键点与 3D 头部姿态；依赖 MMPose 作为姿态后端（检测/分类/关键点转换可独立运行）。模型首次使用自动下载并做 SHA-256 校验，支持 CPU、Colab 与 GPU 视频批量分析，提供 8 个教程笔记本与 CSV/COCO/DLC/SLEAP/NWB 导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RF-DETR-M 检测 + HRNetV2/RTMPose/ViTPose 关键点 + ConvNeXt 属级分类的 Model Zoo
- 68↔48 关键点转换仅需 NumPy，CPU 可运行
- 数据集分两级许可：34,623 张 Tier-1 开放图像 + Tier-2 供参考
- 8 个交互式笔记本，支持 Colab 零配置运行

## 适用场景

- 对灵长类视频做逐帧人脸检测与关键点跟踪并导出标注
- 跨物种的属级自动分类（带弃权机制）
- 个体识别与面部交互行为（轮替发声、朝向）分析

## 场景标签

`人脸识别` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: **A machine learning resource for automated primate face analysis**
> L33: faces = pf.analyze("demos/ateles_000003.jpeg")
> L37: > **Pose backend prerequisite:** `PrimateFace()` runs face detection (`RF-DETR-M`) + 68-point landmarks (`HRNetV2-W

## 星数曲线

```mermaid
xychart-beta
    title "KordingLab/PrimateFace 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-09 17 → 2026-12-10 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `4601a3e61488` · [字段定义](../../DATASET.md)*
