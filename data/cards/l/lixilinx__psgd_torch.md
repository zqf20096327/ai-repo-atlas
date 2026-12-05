# lixilinx/psgd_torch

⭐ 209 · Python · 推送 2026-12-04 · [GitHub](https://github.com/lixilinx/psgd_torch) · 个人维护

**PSGD 二阶优化器的 PyTorch 实现，供深度学习训练使用**

PSGD（Preconditioned SGD）的 PyTorch 实现，是一个通用的二阶优化器，将预条件子估计与 Hessian 拟合问题表述为李群上的强凸优化。提供 Kronecker 积、仿射、低秩近似（LRA）、稠密等多种预条件子，全部基于 matmul、无需显式矩阵求逆。psgd.py 提供底层函数式 API 与 KronWhiten/Newton、LRAWhiten/Newton、DenseNewton 等封装类，并附 DDP/FSDP 包装示例与多个 demo。README 未给出统一的 pip 安装命令；旧版实现已声明弃用。复杂参数除 Kronecker 预条件子外不原生支持复数优化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Kron/仿射/LRA/稠密等多种李群预条件子及其函数式 API
- 封装类接口与 torch.optim.SGD 类似，通过 closure 支持 Hvp 有限差分近似
- 提供 DDP/FSDP 包装示例与 ViT、GPT、逻辑回归等 demo
- 关联 5 篇 arXiv 论文作为理论与基准参考

## 适用场景

- 训练深度学习模型时替换 AdamW/SGD 等一阶优化器
- 需要 Hessian 拟合或梯度/动量白化的优化实验
- 研究二阶优化与李群预条件方法

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L1: ## Pytorch implementation of PSGD
> L4: PSGD (Preconditioned SGD) is a general purpose (mathematical and stochastic, convex and nonconvex) 2nd order optimiz
> L59: One can find the functional APIs for all the preconditioners in Table II in psgd.py. The *update_precond...* and *p

## 星数曲线

```mermaid
xychart-beta
    title "lixilinx/psgd_torch 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-23", "2026-12-05"]
    y-axis "stars" 206 --> 210
    line [208, 207, 208, 209, 209]
```

2026-11-02 208 → 2026-12-05 209（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a1479195bbc1` · [字段定义](../../DATASET.md)*
