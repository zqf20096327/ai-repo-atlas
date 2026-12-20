# dcelisgarza/PortfolioOptimisers.jl

⭐ 35 · Julia · EUPL-1.2 · 推送 2026-12-18 · [GitHub](https://github.com/dcelisgarza/PortfolioOptimisers.jl) · [官网](https://dcelisgarza.github.io/PortfolioOptimisers.jl/stable/) · 个人维护

**Julia 投资组合优化库：从价格表到买入股数的完整流程**

面向 Julia 的投资组合优化库，覆盖从价格数据到最终买入股数的全流程：价格转收益与资产筛选、多种协方差估计与去噪、先验与观点融合（Black-Litterman、熵池化）、50 余种风险度量、多种优化器与在线组合选择，以及约束、交易成本、交叉验证调参、整数股份分配与 Markdown/HTML 报告。基于 JuMP 构建，不内置求解器，需用户自配 Clarabel、HiGHS 等 JuMP 兼容求解器。组件为不可变估计器，可通过构造函数替换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 余种风险度量（CVaR、EVaR、RLVaR、回撤、OWA 等）
- 层级风险平价、HERC、嵌套聚类优化与风险预算
- 四种 Black-Litterman 变体与熵池化观点融合
- 基于 JuMP，支持任何 JuMP 兼容求解器

## 适用场景

- 构建并回测多资产投资组合优化策略
- 对协方差矩阵做去噪、收缩与因子建模
- 用 walk-forward 交叉验证调参并生成组合报告
- 把优化权重转换为可买入的整数股数

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: `PortfolioOptimisers.jl` is a portfolio optimisation (portfolio optimization) library for Julia.
> L78: We compute the returns with `prices_to_returns`. `PortfolioOptimisers.jl` builds its optimisation problems with `Ju

## 星数曲线

```mermaid
xychart-beta
    title "dcelisgarza/PortfolioOptimisers.jl 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-11-21 31 → 2026-12-20 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `414339d23492` · [字段定义](../../DATASET.md)*
