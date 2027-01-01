# kapelner/bartMachine

⭐ 69 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kapelner/bartMachine) · [官网](https://kapelner.github.io/bartMachine/) · 个人维护

**R 及 15 语言包的 BART 贝叶斯加性回归树机器学习库**

实现 Chipman, George & McCulloch 的 BART 算法，支持回归、二/多类分类、有序与删失响应、缺失数据、因果效应（贝叶斯因果森林）、生存与竞争风险、交叉验证、变量重要性与选择、交互检测和收敛诊断（R-hat、ESS、Geweke）。全部计算在一个 C++17 引擎中，各语言包为薄封装层，同一 seed 在任意语言与平台产生逐位相同的结果，模型文件 model.bart 可跨语言互读。v2.0 起 C++ 引擎取代 Java，不再需要 Java/rJava。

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

- 单一 C++17 引擎，15 种语言包共享同一模型文件与逐位一致的结果
- 多链 MCMC 采样与 rank-normalised split R-hat、ESS、Geweke 收敛诊断
- 支持因果效应/贝叶斯因果森林、生存分析、竞争风险、hurdle 模型等扩展模型
- Python 包提供 scikit-learn 风格估计器，JavaScript 版可运行于浏览器（WebAssembly）

## 适用场景

- 在 R 或 Python 中做带不确定性量化（预测区间）的回归与分类
- 估计因果效应并做变量重要性与变量选择
- 在多种语言间训练与部署同一模型（如 R 训练、Go/Java 服务化）
- 对贝叶斯树模型做跨链收敛检查与校准研究

## 场景标签

 · 领域:机器学习/统计建模

## 证据(README 行号)

> L36: bartMachine implements the algorithm of Chipman, George & McCulloch, [BART: Bayesian Additive Regression Trees. The
> L41: All of it is computed in one engine written in C++17 (`R/src`). Each language package is a thin layer that checks
> L44: * **The same seed gives the same bits** in every language, on every platform, for any number of threads.

## 星数曲线

```mermaid
xychart-beta
    title "kapelner/bartMachine 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2027-01-01"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-12-02 67 → 2027-01-01 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1bdb5eb127be` · [字段定义](../../DATASET.md)*
