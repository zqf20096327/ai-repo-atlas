# open-spaced-repetition/srs-benchmark

⭐ 315 · Jupyter Notebook · 推送 2026-12-31 · [GitHub](https://github.com/open-spaced-repetition/srs-benchmark) · [官网](https://github.com/open-spaced-repetition/fsrs4anki/wiki) · 组织维护 · 中文 README

**间隔重复调度算法的预测精度基准评测**

对多种间隔重复（spaced repetition）算法进行统一基准评测的项目：基于约 1 万名 Anki 用户、约 7.27 亿条复习记录的数据集，用 TimeSeriesSplit 按时间切分训练/测试，以 Log Loss、RMSE (bins)、AUC 三个指标比较各算法的预测准确性。覆盖 FSRS 各版本、HLR、Ebisu、DASH、ACT-R、GRU/LSTM/RWKV 等神经网络及多个基线算法，并邀请外部作者提交算法参与评测。结果以均值与 99% 置信区间表格呈现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于约 10k Anki 用户、约 7.27 亿条复习记录的数据集（托管于 Hugging Face）
- TimeSeriesSplit 按时间切分数据，避免用未来信息训练
- 三指标评测：Log Loss、RMSE (bins)、AUC
- 收录 FSRS 系列、HLR、Ebisu、DASH、ACT-R、GRU/LSTM/RWKV 等多类算法

## 适用场景

- 比较不同间隔重复算法的预测准确性
- 为自己的调度算法申请参与基准评测
- 获取用于记忆模型研究的大规模复习数据集

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: This benchmark is designed to assess the predictive accuracy of various algorithms. A multitude of algorithms are ev
> L15: The dataset for the SRS benchmark comes from 10 thousand users who use Anki, a flashcard app. In total, this datase

## 星数曲线

```mermaid
xychart-beta
    title "open-spaced-repetition/srs-benchmark 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 305 --> 316
    line [306, 309, 310, 312, 313, 314, 313, 315, 315]
```

2026-12-03 306 → 2027-01-02 315（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `88aaea1bdc9e` · [字段定义](../../DATASET.md)*
