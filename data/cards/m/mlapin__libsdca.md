# mlapin/libsdca

⭐ 33 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/mlapin/libsdca) · [官网](https://mlapin.github.io/libsdca/) · 个人维护

**面向训练/研究者的高精度分类损失库与 SDCA 求解器**

实现多分类交叉熵、多分类/多标签 SVM hinge、top-k 损失与知识蒸馏损失，以 PyTorch 模块、JAX 函数、NumPy、scikit-learn 估计器、Rust、header-only C++ 与 C 接口提供，支持 CPU 与 CUDA 上的融合核。附带 SDCA 随机对偶坐标上升求解器，训练线性与核分类器并给出对偶间隙的收敛界；提供梯度核验函数与 Colab 笔记本。数值稳定性是核心卖点：高精度参考校验梯度，文档记录残余误差限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交叉熵核在置信预测下避免 softmax 坍塌，可保留低至 subnormal 的梯度值
- 提供 check_cross_entropy_gradient/check_loss 梯度核验工具
- SDCA 求解器在 status==solved 时以对偶间隙给出次优性上界
- 7 种语言接口共享同一损失定义（PyTorch/JAX/NumPy/sklearn/Rust/C++/C）

## 适用场景

- 为 PyTorch/JAX 训练替换数值更稳的交叉熵与 top-k 损失
- 做教师 logits 蒸馏并要求等点梯度严格为零
- 用 SDCA 求解器训练带收敛保证的多分类线性/核分类器
- 排查训练中损失或梯度被舍入为零的问题

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: **libsdca** is an accurate and fast implementation of classification losses: cross-entropy,
> L13: classifiers with the multiclass and multilabel training objectives.

## 星数曲线

```mermaid
xychart-beta
    title "mlapin/libsdca 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-08"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-10 33 → 2026-12-08 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `477179743bca` · [字段定义](../../DATASET.md)*
