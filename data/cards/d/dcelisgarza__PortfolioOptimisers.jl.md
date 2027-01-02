# dcelisgarza/PortfolioOptimisers.jl

⭐ 35 · Julia · EUPL-1.2 · 推送 2026-12-31 · [GitHub](https://github.com/dcelisgarza/PortfolioOptimisers.jl) · [官网](https://dcelisgarza.github.io/PortfolioOptimisers.jl/stable/) · 个人维护

**Julia 投资组合优化库，覆盖从价格表到买入股数**

面向量化投资者与研究者的 Julia 组合优化库：把价格转收益、清洗数据、筛选资产，提供 Gerber/Tyler 等协方差估计与去噪，支持四变体 Black-Litterman、熵池化、50+ 风险度量、层级风险平价与嵌套优化、风险预算、约束与交易成本、滚动交叉验证调参，最终将权重转成整数股并输出 Markdown/HTML 报告。基于 JuMP 构建，自带无求解器，需用户指定 Clarabel/HiGHS 等 JuMP 兼容求解器。文档声明示例不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 风险度量（CVaR/EVaR/RLVaR/回撤等）与四种 Black-Litterman 变体
- 组合式不可变估计器设计：先验、风险度量、约束均可替换
- 基于 JuMP，可使用任意 JuMP 支持的求解器，自带不含求解器
- 覆盖从价格数据到整数股分配与报告绘制的完整流程

## 适用场景

- 构建并回测均值-风险、风险预算或层级风险平价组合
- 加入因子敞口、换手率、集中度等约束的组合优化
- 用滚动交叉验证调参并生成组合报告

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: `PortfolioOptimisers.jl` is a portfolio optimisation (portfolio optimization) library for Julia.
> L28: - **Risk measures.** The library has over 50 of them. Among them are variance, lower moments, mean absolute deviati
> L90: We compute the returns with `prices_to_returns`. `PortfolioOptimisers.jl` builds its optimisation problems with `Ju

## 星数曲线

```mermaid
xychart-beta
    title "dcelisgarza/PortfolioOptimisers.jl 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-17", "2026-12-18", "2027-01-02"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-12-03 32 → 2027-01-02 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1863a376c409` · [字段定义](../../DATASET.md)*
