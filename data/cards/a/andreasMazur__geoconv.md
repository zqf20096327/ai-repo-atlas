# andreasMazur/geoconv

⭐ 38 · Python · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/andreasMazur/geoconv) · 个人维护

**给研究者在3D曲面上做端到端深度学习的Python库**

GeoConv 提供在 3D 弯曲曲面上做深度学习的端到端工具，分为两块：Atlas 类负责三角网格预处理（局部图表计算、模板顶点定义、重心坐标计算），支持 hdf5/npy 存储与图表可视化；ConvBase 类提供多种曲面卷积实现（ISC、GCNN、HSN、GEM-CNN、EMAN 及扩展）。预处理与深度学习框架无关，网络设计同时支持 TensorFlow 与 PyTorch。定位为学术与非商业研究用途，采用 GPL-3.0 许可，要求引用所使用的原始方法论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Atlas 类三步网格预处理，支持图表可视化与 hdf5/npy 存储
- 提供 5 种曲面卷积实现（ISC/GCNN/HSN/GEM-CNN/EMAN）
- 同一 API 同时提供 TensorFlow 与 PyTorch 后端
- ConvBase 提供 signal_pullback、patch_operator 等基础方法

## 适用场景

- 对三角网格或点云数据做端到端的曲面 CNN 训练
- 为网格深度学习实验预处理几何数据
- 在曲面数据上复现或实现多种已发表曲面卷积方法

## 场景标签

 · 领域:几何深度学习/机器学习

## 证据(README 行号)

> L11: **GeoConv** is a Python library that provides end-to-end tools for deep learning on curved surfaces in 3D ambient
> L55: using `TensorFlow` or `Pytorch`. Currently, GeoConv provides implementations for the following surface convolutions
> L112: facilitate academic and non-commercial research on neural networks operating on surface data.

## 星数曲线

```mermaid
xychart-beta
    title "andreasMazur/geoconv 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-12 38 → 2026-12-11 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cd5e89b464db` · [字段定义](../../DATASET.md)*
