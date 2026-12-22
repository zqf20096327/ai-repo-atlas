# Py-hemant/fraud-transaction-detection

⭐ 3 · Python · 推送 2026-12-07 · [GitHub](https://github.com/Py-hemant/fraud-transaction-detection) · 个人维护

**教学用合成交易欺诈检测端到端项目：ML+SQL+Power BI**

基于 12 万条合成金融交易的端到端欺诈检测流水线：数据清洗、EDA、行为特征工程、按时间切分防数据泄露、处理类别不平衡（类权重、PR 阈值调优），对比 Logistic Regression、Random Forest、Gradient Boosting 三种模型并输出风险评估分数。配套 SQL 欺诈分析与双页 Power BI 仪表盘（欺诈概览与模型性能）。作者声明仅用于教学与作品集，非生产系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种分类模型对比，按验证 PR-AUC 选模
- 时间顺序数据切分防泄露，PR 阈值调至 0.9377
- 双页交互 Power BI 仪表盘与 SQL 风险分析查询
- 包含 resume 描述模板与完整项目结构说明

## 适用场景

- 学习金融欺诈检测的完整数据科学流程
- 复现类别不平衡与阈值调优的实践示例
- 作为数据科学作品集项目参考
- 在 Power BI 中探索交易风险分层可视化

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: The project analyzes synthetic financial transactions, identifies suspicious patterns, predicts fraudulent transacti
> L18: - Fraud prediction and risk scoring
> L33: |Machine Learning|Scikit-learn|

## 星数曲线

```mermaid
xychart-beta
    title "Py-hemant/fraud-transaction-detection 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `94610f180661` · [字段定义](../../DATASET.md)*
