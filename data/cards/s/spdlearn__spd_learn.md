# spdlearn/spd_learn

⭐ 43 · Python · BSD-3-Clause · 推送 2026-11-29 · [GitHub](https://github.com/spdlearn/spd_learn) · [官网](http://spdlearn.org/) · 组织维护

**面向神经解码研究者的 SPD 矩阵几何深度学习 PyTorch 库**

纯 PyTorch 的几何深度学习库，针对对称正定（SPD）矩阵数据，提供可微黎曼操作（指数/对数映射、测地距离、平行传输）、SPD 批归一化层，以及 SPDNet、TSMNet、TensorCSPNet、GREEN 等已发表网络架构的参考实现，主打 EEG 信号分类与脑机接口应用。通过 skorch/Braindecode 封装兼容 scikit-learn 流程，支持 CUDA 批量运算。BSD-3 许可，由 Inria、CNRS 等机构支持的研究团队维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可微黎曼流形操作：指数/对数映射、测地距离、Log-Euclidean 均值
- SPD 专用层：BiMap 双线性映射、ReEig 特征值整流、LogEig 切空间投影
- SPDNet/EEGSPDNet/TSMNet/TensorCSPNet/PhaseSPDNet/GREEN 模型实现
- 兼容 scikit-learn 流水线与 Braindecode/MOABB 生态

## 适用场景

- EEG 信号协方差矩阵的分类解码
- 脑机接口（BCI）范式下的运动想象分类研究
- 对 SPD 矩阵数据构建可训练的黎曼神经网络
- 在 scikit-learn 交叉验证流程中嵌入 SPD 深度模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  SPD Learn is a pure PyTorch library for geometric deep learning on Symmetric Positive Definite (SPD) matrices.
> L24: |Built entirely on PyTorch for seamless integration, automatic differentiation, and GPU acceleration out of the box
> L33: |**EEGSPDNet**|Specialized for EEG signal classification. Combines covariance estimation with SPD network layers fo

## 星数曲线

```mermaid
xychart-beta
    title "spdlearn/spd_learn 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-28", "2026-12-01"]
    y-axis "stars" 39 --> 44
    line [41, 40, 42, 43, 43]
```

2026-10-29 41 → 2026-12-01 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `c48f1a3d8163` · [字段定义](../../DATASET.md)*
