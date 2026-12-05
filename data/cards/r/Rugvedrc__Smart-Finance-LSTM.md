# Rugvedrc/Smart-Finance-LSTM

⭐ 15 · HTML · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Rugvedrc/Smart-Finance-LSTM) · 个人维护

**个人理财 web 应用：LSTM 预测月度开销并检测异常**

Flask 构建的个人理财应用，用 TensorFlow/Keras 的 LSTM 按类别预测下月支出，通过 z-score 对比预测与近期历史检测异常消费，并生成财务健康分与预算建议。支持交易录入与 CSV 批量上传（自动去重）、多用户数据隔离（JSON 存储）、演示模式免注册体验。训练管线对比 LSTM/GRU/SimpleRNN/随机森林并保存每类别最优模型；预训练模型随仓库提供，训练为可选步骤。需 Python 3.9+，本地以 pip 依赖与 python app.py 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LSTM 按类别预测下月支出，含趋势与季节性调整
- z-score 异常检测与预测置信度评分
- 训练管线对比 LSTM/GRU/SimpleRNN/随机森林并择优保存
- 演示模式使用预置样本数据，无需注册即可体验

## 适用场景

- 预测自己下月各消费类别的开支
- 发现异常支出模式并按类别管理预算
- 上传 CSV 交易记录进行个人财务分析

## 场景标签

 · 领域:个人理财/预测分析

## 证据(README 行号)

> L3: **A personal finance web app that forecasts next-month spending with LSTM networks**, flags unusual expenses and rec
> L9: - **Expense Prediction** — Per-category next-month forecasts powered by trained LSTM models with trend analysis and 
> L24: |Deep learning|TensorFlow / Keras 2.13 (LSTM, GRU, SimpleRNN)|

## 星数曲线

```mermaid
xychart-beta
    title "Rugvedrc/Smart-Finance-LSTM 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2026-12-05 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0f796db67608` · [字段定义](../../DATASET.md)*
