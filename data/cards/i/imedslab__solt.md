# imedslab/solt

⭐ 269 · Jupyter Notebook · MIT · 推送 2026-12-17 · [GitHub](https://github.com/imedslab/solt) · [官网](https://imedslab.github.io/solt/) · 组织维护

**深度学习数据增强库：多类型样本同步变换**

面向深度学习的数据增强库，将图像、分割掩码、距离图、关键点、边界框与标签放入同一容器，经同一变换管线保持彼此一致；后端为 OpenCV，输出可直接供 PyTorch 使用。支持 ThinPlateSpline 弹性变换、变换流随机选择、几何变换融合与 JSON/YAML 序列化，并提供基于标签/掩码内容的条件增强（LabelIn、MaskHas 等）。README 详述 dtype/通道约束、多进程可复现性与 macOS fork 问题。以 pip 包发布，MIT 许可。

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

- 图像、掩码、距离图、关键点、框与标签在同一容器中同步变换
- 条件增强：按标签或掩码内容选择性地仅增强部分数据
- 管线可序列化为 JSON/YAML，连续几何变换可融合为一次 warp
- PyTorch 张量输出，含 DataLoader 多进程复现与线程安全说明

## 适用场景

- 为图像分割训练同时增强图像与多类掩码
- 医学影像（MRI）与关键点/边界框检测的数据预处理
- 需要可复现增强的多进程训练流程

## 场景标签

 · 领域:机器学习/数据预处理

## 证据(README 行号)

> L9: A data augmentation library for Deep Learning that treats a training sample as a whole: images, segmentation masks,
> L22: - Tensors for PyTorch out of the box, safe for the `DataLoader` workers
> L165: Aleksei Tiulpin,

## 星数曲线

```mermaid
xychart-beta
    title "imedslab/solt 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 268 --> 270
    line [269, 269]
```

2026-11-20 269 → 2026-12-19 269（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7a182d3d8082` · [字段定义](../../DATASET.md)*
