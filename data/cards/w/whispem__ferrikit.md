# whispem/ferrikit

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/whispem/ferrikit) · 个人维护

**Rust 版 scikit-learn 复刻：为无 Python 环境给出一致结果**

以 Rust 重新实现 scikit-learn 1.9.1 的公开 API 的库，目标是对齐其估计器、预处理、指标、模型选择、流水线与可复现性规则。核心机制是差分测试：Python oracle 运行参考版本生成 JSON fixture，Rust 测试逐一比对，参数、错误、警告与数值路径均须一致；并用变异测试验证测试有效。运行时不依赖 Python，Python 仅用于重生成 fixture。早期阶段：585 个公开符号中 25 个已验证、36 个功能性实现，仅支持稠密输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 差分测试对齐 scikit-learn 1.9.1 的参数、错误、警告与数值路径
- 纯 Rust 实现，运行时不需要 Python
- Python oracle + JSON fixture + 变异测试的验证流程
- 已实现 9 个估计器与分类/回归指标，兼容性清单逐符号跟踪进度

## 适用场景

- 把 scikit-learn 原型部署到 Rust 服务且数值必须一致
- 将 Python 机器学习流水线移植到 Rust
- 需要一个与 Python 参考结果逐位对齐的 Rust 机器学习工具

## 场景标签

 · 领域:机器学习/科学计算库

## 证据(README 行号)

> L3: ferrikit aims to reimplement scikit-learn in Rust, with every result checked
> L12: The target is functional parity with the public API of scikit-learn 1.9.1:
> L14: reproducibility rules. The library is pure Rust and does not need Python at

## 星数曲线

```mermaid
xychart-beta
    title "whispem/ferrikit 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-17 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9c07ea1ff4bc` · [字段定义](../../DATASET.md)*
