# imedslab/solt

⭐ 269 · Jupyter Notebook · MIT · 推送 2026-12-12 · [GitHub](https://github.com/imedslab/solt) · [官网](https://imedslab.github.io/solt/) · 组织维护

**深度学习数据增强库：图像/掩码/关键点等同步变换**

solt 是面向深度学习的数据增强库，将图像、分割掩码、距离图、关键点、边界框和标签放入同一容器，经同一条变换管线处理并保持一致性；后端基于 OpenCV，输出可直接用于 PyTorch（含 DataLoader 多进程安全）。支持弹性变换（ThinPlateSpline）、变换流与几何变换融合、管线序列化为 JSON/YAML。限制：图像仅支持 1/3 通道、uint8/uint16 dtype，含关键点时不支持反射填充。以 pip 包分发，附可运行文档与示例。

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

- 多类型标注同容器处理，变换保持彼此一致，不一致时报错
- ThinPlateSpline 弹性变换带动图像、掩码、关键点、边界框
- 连续几何变换融合为一次 warp，管线可序列化为 JSON/YAML
- 输出 PyTorch 张量，对 DataLoader 多进程可复现

## 适用场景

- 为图像分割、关键点检测训练准备同步增强的数据
- 医学影像（MRI）与掩码的增强处理
- 需要增强管线可复现、可序列化的深度学习训练流程

## 场景标签

 · 领域:深度学习工具/数据增强

## 证据(README 行号)

> L9: A data augmentation library for Deep Learning that treats a training sample as a whole: images, segmentation masks,
> L11: together, and every transform keeps them consistent with each other. OpenCV is in its backend, and the result
> L22: - Tensors for PyTorch out of the box, safe for the `DataLoader` workers

## 星数曲线

```mermaid
xychart-beta
    title "imedslab/solt 星数(近 2 点)"
    x-axis ["2026-11-16", "2026-12-15"]
    y-axis "stars" 268 --> 270
    line [269, 269]
```

2026-11-16 269 → 2026-12-15 269（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `13a9161da2d1` · [字段定义](../../DATASET.md)*
