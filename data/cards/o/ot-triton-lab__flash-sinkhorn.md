# ot-triton-lab/flash-sinkhorn

⭐ 229 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ot-triton-lab/flash-sinkhorn) · [官网](https://arxiv.org/abs/2602.03067) · 组织维护

**GPU 上无需存储成本矩阵的熵最优传输 PyTorch 库**

基于 PyTorch + Triton 实现的熵最优传输（Sinkhorn）库，通过流式计算避免存储成对代价矩阵；稠密后端支持平衡与非平衡 OT、梯度、Hessian-vector 积与传输计划应用，另提供多尺度块稀疏的前向-only 方法用于大型 3D 点云。面向在 GPU 上做最优传输计算的研究者与开发者。通过 PyPI 安装，要求 Python ≥3.9、PyTorch ≥2.5、Triton ≥3.1 与 NVIDIA CUDA GPU，附 15 个 Jupyter 示例笔记本。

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

- 流式 Triton 内核，无需存储成对代价矩阵
- 稠密后端支持平衡/松弛边际 OT、梯度与 Hessian-vector 积
- 多尺度块稀疏方法处理大型平衡 3D 点云（前向-only）
- 可从 Hugging Face Kernels Hub 加载

## 适用场景

- 在 GPU 上计算两个点云之间的熵最优传输
- 对最优传输损失做可微梯度流模拟
- 处理大规模 3D 点云的最优传输成本计算

## 场景标签

 · 领域:机器学习/科学计算

## 证据(README 行号)

> L11: **Entropic optimal transport in PyTorch + Triton, without storing the pairwise cost matrix.**
> L13: This package provides the streaming kernels of FlashSinkhorn
> L27: Requires Python ≥3.9, PyTorch ≥2.5, Triton ≥3.1 and an NVIDIA CUDA GPU.

## 星数曲线

```mermaid
xychart-beta
    title "ot-triton-lab/flash-sinkhorn 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-14", "2026-12-22"]
    y-axis "stars" 226 --> 230
    line [227, 228, 229, 229]
```

2026-11-23 227 → 2026-12-22 229（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `92ecf08faf18` · [字段定义](../../DATASET.md)*
