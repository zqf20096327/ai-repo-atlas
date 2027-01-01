# mohammadrezwankhan/zephyrtrade

⭐ 17 · HTML · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mohammadrezwankhan/zephyrtrade) · [官网](https://mktrade.co.business/) · 个人维护

**风电市场研究者的合成预测与报价回测教学实验台**

本地运行的电力市场研究应用：生成合成的风况/天气/价格数据表，比较风电预测报价与直接报价两类策略，对收入进行回测并探索假设性报价，不下真实订单。核心机制包括 NumPy/pandas/scikit-learn/SciPy 研究管线、九种策略对比、SciPy 线性规划交叉校验、可离线运行的便携式单文件 HTML 与本地 Python 服务，数据为合成快照（3,888 条小时观测），明确不验证实时市场数据与真实结算。面向风能学生、预测研究者与开发者。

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

- 合成风电预测、报价优化与收入回测的四模块学习路径
- 浏览器引擎与 Python/SciPy 引擎的数值一致性校验（120 个种子场景误差 <1e-6 DKK）
- 九种策略对比、情景化报价计算与 CSV/JSON 导出
- 完全离线运行：无实时价格、订单或外部连接

## 适用场景

- 学习区分预测质量与经济价值的评估方法
- 对报价策略做可复现的假设性收入回测
- 在离线环境下研究电力市场报价的优化假设

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L67: Research application that generates synthetic wind/weather/price tables, compares wind-forecast and direct-offer st
> L177: The original NumPy/pandas/scikit-learn/SciPy research pipeline, synthetic data,

## 星数曲线

```mermaid
xychart-beta
    title "mohammadrezwankhan/zephyrtrade 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 19
    line [11, 12, 13, 12, 13, 15, 14, 16, 17, 18, 17, 17]
```

2026-12-02 11 → 2027-01-01 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1d547dae31ff` · [字段定义](../../DATASET.md)*
