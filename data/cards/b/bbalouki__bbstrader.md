# bbalouki/bbstrader

⭐ 17 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/bbalouki/bbstrader) · [官网](https://github.com/bbalouki/bbstrader) · 个人维护

**量化交易者的 Python/C++ 混合回测与 MT5 交易工具包**

面向量化研究员与算法交易员的交易工具包，含四大模块：btengine 事件驱动回测引擎（支持向量化快路径、滑点/延迟/隔夜资金成本建模、参数优化与 walk-forward 验证）、metatrader 模块通过 pybind11 提供 C++/Python 双向桥接以对接 MetaTrader 5、trading 模块管理实盘会话与多账户执行、models 模块提供 NLP 情感分析与 VaR/CVaR 风险工具。项目当前处于维护模式，仅修复缺陷，不开发新功能。提供 CLI 与桌面 GUI（Copy Trading），支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 事件驱动回测引擎与向量化研究快路径双模式
- C++/Python 桥接（pybind11）对接 MetaTrader 5
- 滑点、市场冲击、延迟、隔夜资金等执行现实性建模
- VaR/CVaR、蒙特卡洛、PBO 等风险与过拟合诊断工具

## 适用场景

- 在历史数据上回测多资产组合策略并输出 Sharpe/回撤指标
- 通过 MT5 实现低延迟实盘信号生成与下单
- 用 NLP 情感模型生成交易入场信号
- 多账户之间实时跟单（Copy Trading）

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L30: Imagine having the raw, blistering speed of C++ for your high-frequency trades, combined with Python's ecosystem fo
> L57: 1. **C++ for Speed**: Core classes like `MetaTraderClient` handle high-performance tasks. Inject Python handlers fo
> L38: - **Blazing Speed with C++ Core**: Compile your strategy logic in native C++ for deterministic, low-latency executi

## 星数曲线

```mermaid
xychart-beta
    title "bbalouki/bbstrader 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `846ee995fe06` · [字段定义](../../DATASET.md)*
