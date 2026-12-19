# dcelisgarza/PortfolioOptimisers.jl

⭐ 35 · Julia · EUPL-1.2 · 推送 2026-12-18 · [GitHub](https://github.com/dcelisgarza/PortfolioOptimisers.jl) · [官网](https://dcelisgarza.github.io/PortfolioOptimisers.jl/stable/) · 个人维护

**Julia 投资组合优化库：50+风险度量与层级优化**

面向 Julia 的投资组合优化库，组件为不可变估计器、可组合替换先验/风险度量/约束。提供均值-风险、风险预算、层级风险平价、HERC、嵌套聚类优化等优化器，50+ 风险度量（CVaR/EVaR/RLVaR、回撤类等），四种 Black-Litterman 变体与熵池化，Gerber 等协方差估计及去噪，支持预算/基数/换手等约束，基于 JuMP 构建（不自带求解器，需自行提供），支持 walk-forward 交叉验证与超参调优，离散分配可将权重转为整股数量。通过 Julia 包管理器安装。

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

- 50+ 风险度量（方差、CVaR、EVaR、RLVaR、多类回撤、偏度峰度等）
- 层级风险平价、HERC、嵌套聚类优化、风险预算等优化器
- 四种 Black-Litterman 变体、熵池化与意见池化先验
- 基于 JuMP，可接入任何 JuMP 支持的求解器

## 适用场景

- 计算最小方差或风险预算组合权重
- 用 Black-Litterman/熵池化引入观点做资产配置
- walk-forward 交叉验证回测组合策略
- 将权重按现金金额转换为整股买入方案

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: `PortfolioOptimisers.jl` is a portfolio optimisation (portfolio optimization) library for Julia.
> L20: - The optimisers include mean-risk, risk budgeting and relaxed risk budgeting, near-optimal centering, hierarchical

## 星数曲线

```mermaid
xychart-beta
    title "dcelisgarza/PortfolioOptimisers.jl 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-11-20 31 → 2026-12-19 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `cd2eb58f59f8` · [字段定义](../../DATASET.md)*
