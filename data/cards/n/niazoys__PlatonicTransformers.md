# niazoys/PlatonicTransformers

⭐ 67 · Python · MIT · 推送 2026-10-27 · [GitHub](https://github.com/niazoys/PlatonicTransformers) · 组织维护

**给科研人员提供具几何等变性的 Transformer 研究实现**

ICML 2026 论文的配套研究代码，实现 Platonic Transformer：通过 frame-relative attention 在有限旋转-反射群上并行计算注意力，为标准 Transformer 引入近似 SE(2)/E(2)/SE(3)/E(3) 等变性，且不增加计算开销。支持 CIFAR-10、ImageNet、QM9、OMol25、ScanObjectNN 五类任务的训练，提供统一入口 meta_main.py、YAML 配置与 CLI 覆盖，可选 FlashAttention-2/3 后端，并包含 QM9 流匹配分子生成脚本。安装需 Python 3.12+、PyTorch 2.3+、CUDA 12.1+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于柏拉图立体对称群的等变注意力（四面体12/八面体24/二十面体60阶）
- 支持标量/向量特征的统一等变输入输出
- 去掉 softmax 得到线性时间的动态群卷积变体
- 可选 FlashAttention-2/3 图模式注意力后端

## 适用场景

- 在 CIFAR-10、ScanObjectNN、QM9、OMol25 上复现论文实验
- 为分子性质预测和力场训练构建等变 Transformer
- 在 3D 点云分类中引入旋转等变归纳偏置
- 用流匹配采样生成 QM9 分子

## 场景标签

 · 领域:科研/几何深度学习

## 证据(README 行号)

> L18: **Platonic Transformers** provide a drop-in method to build geometric inductive biases into the standard Transforme
> L23: - **Cross-domain applicability.** Competitive results across CIFAR-10 (images), ScanObjectNN (3D), QM9 & OMol25 (mo
> L142: |Dataset|Task|Description|

## 星数曲线

```mermaid
xychart-beta
    title "niazoys/PlatonicTransformers 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-19", "2026-12-26"]
    y-axis "stars" 64 --> 68
    line [65, 66, 67, 67]
```

2026-11-27 65 → 2026-12-26 67（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bc2ffaae131b` · [字段定义](../../DATASET.md)*
