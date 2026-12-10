# GoodyNick/freqai-custom-models

⭐ 10 · Python · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/GoodyNick/freqai-custom-models) · [官网](https://www.freqtrade.io/en/stable/) · 个人维护

**为 Freqtrade FreqAI 提供即拷即用的 LSTM/TCN 自定义模型文件**

面向 Freqtrade 量化交易用户的 FreqAI 自定义模型集合：每个模型（LSTM 回归器、分位数 TCN 回归器）为单文件，放入 user_data/freqaimodels/ 即可由 FreqAI 按文件路径加载，不修改 freqtrade 包本体，升级不受影响。两个模型均预测波动率归一化的前瞻收益分数，TCN 通过 softplus 结构保证分位数不交叉，并用分位数宽度在预测不确定时跳过入场。附带三个策略、回测配置、结果分析脚本和模型技能（Spearman IC、方向命中率、分位数校准）度量脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件即拷即用模型，无需修改 freqtrade 核心，升级后仍可用
- TCN 分位数头通过 softplus 偏移在结构上保证 q_low ≤ q_med ≤ q_high
- skill.py 直接度量模型预测能力（IC/命中率/分位数校准），可在回测前快速检验
- scripts/verify.py 断言因果填充未被破坏，防止未来信息泄漏

## 适用场景

- 在 Freqtrade 中用自定义 LSTM/TCN 模型做加密货币回测研究
- 用分位数宽度作为置信过滤，不确定时跳过交易入场
- 回测前先检查模型是否真的有预测能力（IC 近零则停手）
- 按同一模式扩展自己的单文件 FreqAI 模型

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: A small collection of self-contained FreqAI
> L25: Both models predict a volatility-normalised forward-return score in `[-1, 1]`.
> L114: `--freqaimodel` is required and resolves to

## 星数曲线

```mermaid
xychart-beta
    title "GoodyNick/freqai-custom-models 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `5409e9e7f77b` · [字段定义](../../DATASET.md)*
