# NayakwadiS/NSE-Neuron

⭐ 32 · Python · MIT · 推送 2026-10-28 · [GitHub](https://github.com/NayakwadiS/NSE-Neuron) · 个人维护

**为印度 NSE 股票预测 5 日 OHLC 价格与买卖信号**

面向印度国家证券交易所（NSE）上市股票的深度学习预测工具：抓取历史行情数据，用 LSTM、BiLSTM、GRU、CNN-LSTM 四种模型预测未来 5 个交易日的 High/Low/Close 价格，并输出 BUY/HOLD/SELL 信号与市场状态（BULL/BEAR/SIDEWAYS）检测，按 RMSE 排名各模型。提供一键启动的 Web UI（React + FastAPI）与命令行两种运行方式，界面含可缩放 OHLC 蜡烛图与预测叠加，并有已训练模型权重的缓存管理面板。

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

- 4 种深度学习模型（LSTM/BiLSTM/GRU/CNN-LSTM），各带独立信号分类器
- Run All 模式一次性训练全部模型并按 RMSE 排名
- 市场状态检测（BULL/BEAR/SIDEWAYS）并推荐适配模型
- Web UI 与命令行两种使用方式，含蜡烛图预测可视化

## 适用场景

- 查看某只 NSE 股票未来 5 日的预测价格区间
- 比较四种模型在同一标的上的预测误差
- 在 UI 中浏览和清理已训练的模型权重

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L14: NSE-Neuron fetches historical data for any NSE-listed stock and uses deep learning to forecast the next **5 trading
> L22: - 🤖 **4 models** — LSTM · BiLSTM · GRU · CNN-LSTM, each with its own signal classifier

## 星数曲线

```mermaid
xychart-beta
    title "NayakwadiS/NSE-Neuron 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2026-12-31", "2027-01-02"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-12-03 29 → 2027-01-02 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `39d0928cd9d6` · [字段定义](../../DATASET.md)*
