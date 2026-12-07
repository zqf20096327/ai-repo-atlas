# spdlearn/spd_learn

⭐ 43 · Python · BSD-3-Clause · 推送 2026-12-05 · [GitHub](https://github.com/spdlearn/spd_learn) · [官网](http://spdlearn.org/) · 组织维护

**面向神经解码研究者的 SPD 矩阵几何深度学习 PyTorch 库**

纯 PyTorch 实现的库，针对对称正定（SPD）矩阵数据提供可微黎曼运算（指数/对数映射、测地距离、平行传输）、专用层（BiMap/ReEig/LogEig、SPD 批归一化）及已发表架构的参考实现，如 SPDNet、EEGSPDNet、TSMNet、TensorCSPNet 等，主要面向 EEG 信号分类与 BCI 神经解码研究。兼容 scikit-learn 管线（经 skorch/Braindecode 封装），要求 Python 3.11+ 与 PyTorch 2.0+，BSD-3 许可，由 Inria、CNRS 等机构支持。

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

- 可微黎曼运算工具包：指数/对数映射、测地距离、Log-Euclidean 均值
- SPDNet、EEGSPDNet、TSMNet、TensorCSPNet 等已发表架构的参考实现
- SPD 专用批归一化层与 GPU 批处理运算
- 经 skorch/Braindecode 封装接入 scikit-learn 管线与交叉验证

## 适用场景

- 对 EEG 协方差矩阵特征做黎曼几何深度学习分类
- BCI 竞赛数据集上的神经解码模型复现与基准测试
- 在自定义 SPD 矩阵数据上构建和训练几何神经网络

## 场景标签

 · 领域:科研/脑机接口与神经解码

## 证据(README 行号)

> L5:  SPD Learn is a pure PyTorch library for geometric deep learning on Symmetric Positive Definite (SPD) matrices.
> L33: |**EEGSPDNet**|Specialized for EEG signal classification. Combines covariance estimation with SPD network layers fo
> L131: SPD Learn is an open-source project contributed by researchers for researchers.

## 星数曲线

```mermaid
xychart-beta
    title "spdlearn/spd_learn 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-28", "2026-12-07"]
    y-axis "stars" 39 --> 44
    line [40, 42, 43, 43]
```

2026-11-07 40 → 2026-12-07 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0e9c42345d9c` · [字段定义](../../DATASET.md)*
