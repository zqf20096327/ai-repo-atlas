# nirholas/lstm-bitcoin-prediction.ipynb

⭐ 28 · Jupyter Notebook · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/nirholas/lstm-bitcoin-prediction.ipynb) · [官网](https://three.ws) · 个人维护

**教学 notebook：用 Keras LSTM 演示比特币次日价格预测**

单文件自包含的 Jupyter notebook：从 CryptoCompare 下载每日 BTC/USD K 线，按时间切分训练/测试集，构造 7 天滑窗并归一化，训练 20 单元 LSTM（MAE 损失、Adam 优化器）预测次日收盘价，并绘制价格与日收益对比图。保存的输出展示预测日收益相关性为 -0.09、整体后移一天则达 0.99，说明模型主要复述最新已知价格。需 CryptoCompare API key，CPU 训练约 3 秒/epoch。声明非金融建议，LICENSE 保留所有权利。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数据下载、建模、训练、评估绘图全部在一个 notebook 内完成
- 已提交的运行输出展示一日滞后现象（收益相关性 -0.09，后移一天为 0.99）
- 参数集中在单一单元格可调（窗口长度、神经元数、epoch 等）
- 数据辅助函数自带无需联网的单元测试

## 适用场景

- 学习 LSTM 时间序列预测的完整流程
- 演示仅用历史价格预测为何不具可交易性
- 更换币种或报价货币重跑同一预测流程

## 场景标签

`金融量化` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L96: A single Jupyter notebook that walks through time-series forecasting with an LSTM (long short-term memory) recurren
> L104: Not in a way you can trade on, and the notebook measures that instead of hiding it. In the saved run the test MAE 

## 星数曲线

```mermaid
xychart-beta
    title "nirholas/lstm-bitcoin-prediction.ipynb 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-24 28 → 2026-12-23 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f3e8f3ea6bb3` · [字段定义](../../DATASET.md)*
