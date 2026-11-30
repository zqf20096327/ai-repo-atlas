# daac-tools/rucrf

⭐ 13 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/daac-tools/rucrf) · 组织维护

**纯 Rust 实现的 CRF 训练与估计库**

rucrf 提供 Rust 语言编写的条件随机场（CRF）训练器与估计器，支持变长边的格结构、L1/L2 正则化，训练优化器默认为 L-BFGS（L1 时用 OWL-QN），可切换为 mini-batch SGD，并支持训练阶段多线程。L1 正则化在 SGD 下采用累积惩罚方法，训练出的模型是稀疏的。面向需要 CRF 序列建模的 Rust 开发者，通过 Crates.io 分发并附带文档与示例代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现的 CRF 训练器与估计器
- 支持 L1/L2 正则化与变长边格结构
- 提供 L-BFGS 与 mini-batch SGD 两种优化器
- 训练阶段支持多线程

## 适用场景

- 在 Rust 项目中训练序列标注的 CRF 模型
- 用训练好的模型做序列预测估计
- 需要稀疏模型时使用 L1 正则化训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: *rucrf* contains a trainer and an estimator for Conditional Random Fields (CRFs).
> L12: - [x] L-BFGS and mini-batch stochastic gradient descent (SGD) optimizers, and

## 星数曲线

```mermaid
xychart-beta
    title "daac-tools/rucrf 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-11-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-29 13 → 2026-11-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `39b76ec406d1` · [字段定义](../../DATASET.md)*
