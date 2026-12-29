# daac-tools/rucrf

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/daac-tools/rucrf) · 组织维护

**纯 Rust 实现的条件随机场（CRF）训练与预测库**

rucrf 提供 CRF（条件随机场）的训练器与估计器，以 Rust crate 形式发布。训练支持可变长度边的格结构、L1/L2 正则化、L-BFGS（L1 时用 OWL-QN）与 mini-batch SGD 两种优化器，SGD 的 L1 正则采用累积惩罚方法使模型稀疏，训练过程支持多线程。适合需要在 Rust 生态中训练与使用 CRF 模型的开发者；README 未提供安装之外的部署说明，示例以代码片段形式给出。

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

- 支持可变长度边的格（lattice）结构
- L1/L2 正则化，L1 用 OWL-QN 或累积惩罚方法
- L-BFGS 与 mini-batch SGD 两种优化器
- 训练阶段多线程支持

## 适用场景

- 在 Rust 项目中训练序列标注 CRF 模型
- 用训练好的模型做序列预测/估计
- 需要稀疏模型时用 SGD + L1 正则化训练

## 场景标签

 · 领域:机器学习库

## 证据(README 行号)

> L8: *rucrf* contains a trainer and an estimator for Conditional Random Fields (CRFs).
> L12: - [x] L-BFGS and mini-batch stochastic gradient descent (SGD) optimizers, and

## 星数曲线

```mermaid
xychart-beta
    title "daac-tools/rucrf 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5523815bcbe0` · [字段定义](../../DATASET.md)*
