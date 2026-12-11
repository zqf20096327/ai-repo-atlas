# spdlearn/spd_learn

⭐ 43 · Python · BSD-3-Clause · 推送 2026-12-08 · [GitHub](https://github.com/spdlearn/spd_learn) · [官网](https://spdlearn.org) · 组织维护

**面向神经解码的 SPD 矩阵几何深度学习 PyTorch 库**

基于 PyTorch 的对称正定（SPD）矩阵几何深度学习库：提供可微黎曼操作（指数/对数映射、测地距离、平行传输）、SPD 专用层（BiMap/ReEig/LogEig）与 SPD 批归一化，并收录 SPDNet、EEGSPDNet、TSMNet、TensorCSPNet 等已发表论文架构的 PyTorch 实现。面向使用 EEG 协方差矩阵做解码的研究者，通过 skorch/Braindecode 包装器兼容 scikit-learn 流程；要求 Python 3.11+ 与 PyTorch 2.0+，BSD-3 许可，由 Inria/CNRS 等机构支持。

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

- 可微黎曼运算工具集：指数/对数映射、测地距离、Log-Euclidean 均值
- 已发表论文模型的参考实现（SPDNet、TSMNet、GREEN 等）
- 通过 skorch/Braindecode 包装器兼容 scikit-learn 管线
- 纯 PyTorch 实现，支持批处理与 CUDA 加速

## 适用场景

- EEG 信号分类与脑机接口解码实验
- 复现 SPD 流形上的已发表深度学习模型
- 把 SPD 网络层嵌入现有 scikit-learn/PyTorch 工作流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  SPD Learn is a pure PyTorch library for geometric deep learning on Symmetric Positive Definite (SPD) matrices.
> L36: |**EEGSPDNet**|Specialized for EEG signal classification. Combines covariance estimation with SPD network layers fo
> L48: - **GPU Accelerated** — Full CUDA support with efficient batched operations. Leverage PyTorch's automatic different

## 星数曲线

```mermaid
xychart-beta
    title "spdlearn/spd_learn 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-28", "2026-12-11"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-11-12 42 → 2026-12-11 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `507bcd88487a` · [字段定义](../../DATASET.md)*
