# iksungk/NeAT

⭐ 10 · Python · NOASSERTION · 推送 2026-01-15 · [GitHub](https://github.com/iksungk/NeAT) · 组织维护

**面向双光子荧光显微镜的神经场像差估计与校正代码**

论文《Neural fields for Adaptive Optical Two-photon Fluorescence Microscopy》的配套代码，以三个脚本组织：neat_learning.py 从单个 3D 图像栈估计系统/样品像差并恢复结构信息（无需外部训练数据），输出结构、PSF、Zernike 系数及可直接应用于 SLM 的校正相位图；neat_conj_est.py 基于六个标定图像栈以仿射变换估计共轭误差；neat_conj_corr.py 施加逆变换生成修正后的 SLM 图案；支持采样运动伪影的逐层配准校正，附带示例图像栈数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从单个 3D 图像栈估计像差与结构，无需外部训练数据
- 输出可直接加载到 SLM 的 8 位校正相位图（255=1 波）
- 六栈标定流程估计并补偿成像系统共轭误差
- 支持采样运动伪影的自适应逐层校正

## 适用场景

- 对自有双光子显微镜系统做像差估计与 SLM 校正
- 商用显微镜的共轭误差标定与补偿
- 带运动样品的在体成像后处理校正

## 场景标签

`图像视频处理` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains the code for Neural fields for Adaptive Optical Two-photon Fluorescence Microscopy (NeAT). 
> L19: Core routine that takes a 3D image stack as input and outputs aberration and structural estimations. Key physical p

## 星数曲线

```mermaid
xychart-beta
    title "iksungk/NeAT 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `b5b8e8a5770e` · [字段定义](../../DATASET.md)*
