# ot-triton-lab/flash-sinkhorn

⭐ 230 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ot-triton-lab/flash-sinkhorn) · [官网](https://arxiv.org/abs/2602.03067) · 组织维护

**GPU 上的熵正则最优传输 PyTorch+Triton 库**

以 PyTorch 与 Triton 实现的熵正则最优传输库，核心机制是流式计算、不存储成对代价矩阵。密集后端支持平衡与非平衡边际 OT、梯度、Hessian-vector 积与传输计划应用，并提供流式 c-transform 支持半对偶目标；FlashSinkhorn 2 提供多尺度块稀疏求解器，仅前向、不支持梯度与 HVP。通过 pip 安装，要求 Python≥3.9、PyTorch≥2.5、Triton≥3.1 与 NVIDIA CUDA GPU，另在 Hugging Face Kernels Hub 分发。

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

- 流式核计算熵最优传输，不存储成对代价矩阵
- 密集后端支持梯度、Hessian-vector 积与半对偶目标
- FS2 多尺度块稀疏求解器面向大规模 3-D 点云
- 附带 15 个 notebook 示例与基准测试脚本

## 适用场景

- 计算两个点云之间的可微最优传输损失
- 对数万粒子做梯度流计算
- 在大规模 3-D 点云上前向求解传输代价
- 运行传输图与嵌入等 notebook 示例

## 场景标签

 · 领域:机器学习/科学计算

## 证据(README 行号)

> L11: **Entropic optimal transport in PyTorch + Triton, without storing the pairwise cost matrix.**
> L17: Dense backends support balanced and relaxed-marginal OT, gradients, supported Hessian-vector products,

## 星数曲线

```mermaid
xychart-beta
    title "ot-triton-lab/flash-sinkhorn 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-14", "2026-12-25", "2026-12-26"]
    y-axis "stars" 226 --> 231
    line [227, 228, 229, 230, 230]
```

2026-11-27 227 → 2026-12-26 230（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `03d516d205b9` · [字段定义](../../DATASET.md)*
