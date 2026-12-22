# pdhimal1/AI-Project

⭐ 30 · Jupyter Notebook · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/pdhimal1/AI-Project) · [官网](https://ai-project-tau-ten.vercel.app) · 个人维护

**基于 SVM 与技术指标预测下一交易日股价的桌面/网页应用**

从 Yahoo Finance 读取历史价格，计算 RSI、MACD、SMA、EMA 技术指标作为特征，用 scikit-learn 的 SVM（RBF 核）训练模型，预测下一交易日收盘价，并自动跳过周末与假日。提供 Tkinter GUI（自动补全、交互图表、90/180/360 天训练期选择）与部署在 Vercel 上的 JavaScript 网页版（含 20 天 walk-forward 回测）。README 声明仅供教育用途，预测不保证准确。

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

- SVM（RBF 核）预测下一交易日收盘价
- RSI/MACD/SMA/EMA 技术指标作为特征
- 网页版含 20 天 walk-forward 回测，对比'不变'基线
- 训练期可选 90/180/360 天

## 适用场景

- 查看某只股票下一交易日的预测价格与历史走势图
- 对比不同训练期长度下的预测结果
- 学习机器学习结合技术指标做时间序列预测的流程

## 场景标签

 · 领域:金融/个人工具

## 证据(README 行号)

> L3: A user-friendly stock price prediction application powered by Machine Learning and Technical Analysis.
> L188: 4. **Machine Learning** - SVM algorithm learns patterns from historical data

## 星数曲线

```mermaid
xychart-beta
    title "pdhimal1/AI-Project 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-23 30 → 2026-12-22 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `376ca7569560` · [字段定义](../../DATASET.md)*
