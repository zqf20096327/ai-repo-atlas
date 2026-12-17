# lntangu/AMDE-Autonomous-ML-Discovery-Engine

⭐ 4 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lntangu/AMDE-Autonomous-ML-Discovery-Engine) · [官网](https://amde-autonomous-ml-discovery-engine.pages.dev/) · 个人维护

**面向结构化数据的 AutoML 工具包，含可复现模型搜索**

AMDE 是一个 Python AutoML 工具包，提供兼容 scikit-learn 接口的表格分类与回归估计器、时间/评估预算约束下的可复现模型搜索，以及以 AlgIR 与 E-Graph 表达和改写优化器更新规则的实验性发现组件。V7 Alpha 增加类型化优化器 IR、等价饱和改写和 Rust/PyO3 原生运行时，明确声明不承诺准确率或速度优势；不使用 CUDA，GPU 执行为实验性，macOS 不在受支持安装目标内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- scikit-learn 兼容的 AMDEClassifier/AMDERegressor 估计器接口
- 时间与评估预算约束下的模型搜索与 SQLite/WAL 哈希链事件账本
- 类型化 AlgIR 与 Python/Rust 双 E-Graph 实现，含 IEEE-754 回归测试
- Rust/PyO3 ACR 运行时报告 CPU SIMD 路径与 wgpu 设备发现

## 适用场景

- 对表格数据跑有预算约束的自动化分类/回归搜索
- 研究优化器更新规则的表示与有界原生执行
- 需要本地可审计、可复现实验流程的 ML 工程

## 场景标签

`MLOps` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: AMDE (Autonomous Machine Learning Discovery Engine) is a Python toolkit for tabular classification and regression, r
> L11: - Developers evaluating an AutoML API for structured data.
> L69: The classifier and regressor follow the scikit-learn estimator interface. They provide `fit`, `predict`, and `score

## 星数曲线

```mermaid
xychart-beta
    title "lntangu/AMDE-Autonomous-ML-Discovery-Engine 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-17 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `a5c7fd95e443` · [字段定义](../../DATASET.md)*
