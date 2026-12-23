# AbdallahMabrouk1/superstore-profit-margin-regression

⭐ 3 · HTML · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AbdallahMabrouk1/superstore-profit-margin-regression) · 组织维护 · 中文 README

**用机器学习回归预测 Superstore 订单利润率的教程项目**

基于 Tableau 样例 Superstore 数据集（9,994 行订单）的回归项目，预测目标为利润率（Profit/Sales）而非原始利润，以避免大额订单主导目标分布。流程覆盖 EDA、渐进式建模（线性回归、决策树、随机森林、HistGradientBoostingRegressor）、5 折交叉验证与 GroupKFold 泄漏检查、误差分析。以 Jupyter Notebook 形式提供，附 requirements.txt，并含一份阿拉伯语项目指南 HTML。由 11 人团队完成，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以利润率（Profit/Sales）为回归目标并论证其稳定性
- GroupKFold 按 Order ID 检查订单级泄漏（与 KFold 差异 ≤0.001）
- 最佳模型 HistGradientBoostingRegressor 测试 R²=0.963
- 附阿拉伯语完整项目指南 HTML

## 适用场景

- 学习防泄漏的机器学习回归完整流程
- 复现零售订单利润率的建模与误差分析
- 教学场景中演示交叉验证与泄漏检查方法

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Machine learning regression project that predicts how profitable an order line will be — its **profit margin** (`Pro
> L7: Raw profit is dominated by a few very large orders (up to ~$22,600 in sales), which makes it an unstable regression 

## 星数曲线

```mermaid
xychart-beta
    title "AbdallahMabrouk1/superstore-profit-margin-regression 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8316216895e3` · [字段定义](../../DATASET.md)*
