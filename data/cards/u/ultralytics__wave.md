# ultralytics/wave

⭐ 97 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/ultralytics/wave) · [官网](https://ultralytics.com) · 组织维护

**粒子物理探测器的深度学习波形信号读出与重建库**

Ultralytics WAVE（Waveform Vector Exploitation）为全波形飞行时间粒子探测器提供基于深度学习的信号读出与重建，面向粒子物理研究者。同一方法提供 PyTorch 与 TensorFlow 两种实现（train.py 与 train_tf.py），需 Python 环境及 requirements.txt 中的依赖，输入为 data/wavedata25ns.mat 数据文件（其 GCS 自动下载已失效），另含在 Google Cloud Platform 上运行的脚本。随附 arXiv 论文引用要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时提供 PyTorch 与 TensorFlow 两种实现
- 支持在 Google Cloud Platform 上运行实验
- 配套示例图像展示波形分析与训练过程
- 关联 arXiv:1811.05875 论文

## 适用场景

- 对飞行时间粒子探测器的全波形数据做机器学习信号重建
- 在粒子物理研究中复现 WAVE 方法的训练流程
- 在 GCP 上运行波形模型实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Here, we introduce **WA**veform **V**ector **E**xploitation (WAVE), a novel approach leveraging Deep Learning to rea
> L16: The primary goal of this project is to develop and share advanced Machine Learning techniques applicable to full-wa
> L48: - **PyTorch Implementation**: Run `python train.py --epochs 5000 --var 3` for the PyTorch-based model. The script e

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/wave 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-18"]
    y-axis "stars" 89 --> 98
    line [90, 91, 94, 95, 97, 97]
```

2026-11-19 90 → 2026-12-18 97（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d5b33c122756` · [字段定义](../../DATASET.md)*
