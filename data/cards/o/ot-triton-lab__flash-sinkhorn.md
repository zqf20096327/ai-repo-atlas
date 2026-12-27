# ot-triton-lab/flash-sinkhorn

⭐ 230 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ot-triton-lab/flash-sinkhorn) · [官网](https://arxiv.org/abs/2602.03067) · 组织维护

**面向研究者的 GPU 熵最优传输 PyTorch+Triton 库**

在 PyTorch 与 Triton 上实现的熵正则最优传输库，流式计算避免存储两两代价矩阵。提供稠密与多尺度块稀疏两种后端：稠密后端支持平衡/非平衡 OT、梯度与 Hessian-vector 积；FS2 多尺度后端仅前向，面向大规模三维点云。提供 pip 安装、17 个示例 notebook、Hugging Face Kernels 加载方式及基准测试模块。要求 Python≥3.9、PyTorch≥2.5、Triton≥3.1 与 NVIDIA CUDA GPU。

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

- 流式内核计算熵最优传输，无需存储 pairwise 代价矩阵
- 稠密后端支持梯度、Hessian-vector 积与半对偶 c-transform
- FS2 多尺度块稀疏求解器面向大规模 3-D 点云（仅前向）
- 17 个示例 notebook 与基准/精度验证脚本

## 适用场景

- 计算两个点云之间的可微最优传输损失并做梯度流
- 大规模三维点云的 OT 距离计算
- 复现论文中的输运图与嵌入实验

## 场景标签

 · 领域:机器学习/科学计算

## 证据(README 行号)

> L11: **Entropic optimal transport in PyTorch + Triton, without storing the pairwise cost matrix.**
> L30: Requires Python ≥3.9, PyTorch ≥2.5, Triton ≥3.1 and an NVIDIA CUDA GPU.

## 星数曲线

```mermaid
xychart-beta
    title "ot-triton-lab/flash-sinkhorn 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-14", "2026-12-25", "2026-12-27"]
    y-axis "stars" 226 --> 231
    line [227, 228, 229, 230, 230]
```

2026-11-28 227 → 2026-12-27 230（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `61313e3fbff4` · [字段定义](../../DATASET.md)*
