# RistoAle97/centered-kernel-alignment

⭐ 89 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/RistoAle97/centered-kernel-alignment) · 个人维护

**面向研究者的 PyTorch 神经网络表征相似度 CKA 计算库**

以 PyTorch 实现的 Centered Kernel Alignment（CKA）计算库，基于 HSIC 度量两层特征表征之间的相似性。支持线性 CKA 的无偏估计器与 minibatch 版本，避免在全数据集上保存激活值的内存开销，使大批量或深网络的比较可行。README 指出因 Captum 尚未内置 CKA 变体而构建，主要面向个人与学术用途，不保证对所有模型可用。以 Python 包形式经 PyPI 或源码安装，附 examples 目录展示两种基本使用场景。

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

- 基于 HSIC 实现神经网络层间表征相似度 CKA 计算
- 提供 HSIC 无偏估计与 minibatch 版 CKA，值与 batch size 无关
- 支持 PyPI / 源码 / clone 三种安装方式，torch-backend 自动适配
- 基于 representation_similarity 等三个开源实现构建

## 适用场景

- 比较同一模型不同层之间的表征相似性
- 比较共享相同架构的不同模型所学表征的差异
- 在宽深网络研究中做 minibatch 的 CKA 分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: > Centered Kernel Alignment (CKA) [1] is a similarity index between representations of features in neural networks,
> L36: where $\tilde{K}$ and $\tilde{L}$ are obtained by setting the diagonal entries of $K$ and $L$ to zero. Finally, we 

## 星数曲线

```mermaid
xychart-beta
    title "RistoAle97/centered-kernel-alignment 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-19"]
    y-axis "stars" 82 --> 90
    line [83, 85, 86, 87, 88, 89, 89]
```

2026-11-20 83 → 2026-12-19 89（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6532e704f6c3` · [字段定义](../../DATASET.md)*
