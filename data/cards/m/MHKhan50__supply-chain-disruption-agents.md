# MHKhan50/supply-chain-disruption-agents

⭐ 9 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/MHKhan50/supply-chain-disruption-agents) · 个人维护

**FMCG 供应链需求预测与缺货预警的复现研究项目**

基于 SupplyGraph 真实快消数据（41 产品、31 周）做两件事：提前 1-2 周预测各产品订货量（8 个模型对比，含 SBA/TSB 等间歇需求方法与 ridge/梯度提升），以及对产品周做缺货预警（低于 70% 交付即短缺，logistic 回归 AUROC 0.79）。采用 rolling origin 防泄漏设计并有测试验证。一条命令完成安装、测试、下载、回测与出图，输出指标 JSON、逐周预测 CSV 与图表。局限：单公司、31 周历史、无价格促销数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个订货预测模型与 3 个缺货预警模型的对比基准
- rolling origin 回测设计与防泄漏测试
- 配对 bootstrap 置信区间（2,000 次重采样）
- 一条命令复现全流程（约 30 秒，CPU）

## 适用场景

- 复现间歇需求预测方法与学习型模型的对比结论
- 在真实供应链数据上评估缺货预警方案
- 学习防泄漏的时间序列回测工程实践

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L6: **One and two weeks ahead, how much will each product be ordered, and which products will be under-delivered to
> L55: |Learned|ridge on log lags, ridge with sub-group (graph) lags, gradient boosting with Poisson loss on all signals|
> L68: - logistic regression on 4 lags of the four signals

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/supply-chain-disruption-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `573b2ef09861` · [字段定义](../../DATASET.md)*
