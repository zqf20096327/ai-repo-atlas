# davidalmeida90/quant-models

⭐ 44 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/davidalmeida90/quant-models) · 个人维护

**量化金融模型的 Python 开源实现合集，配免费数据**

将作者在 davidariasfinance.com 发布的量化金融模型以 Python 代码开源：覆盖 Black-Scholes 与 Greeks、波动率曲面（含神经网络拟合）、deep hedging、HRP 等组合构建、Monte Carlo 与二叉树定价等。每个模型文件夹含可独立运行的 model.py、notebook、图表与数据，全部基于免费市场数据或模拟路径运行，站点上的结果均出自本仓库代码，定位为教育与研究用途。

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

- 约 20 组模型实现：定价、Greeks、波动率曲面、deep hedging、组合优化
- 每个文件夹含可独立运行的 model.py 与配套 notebook
- 神经网络波动率曲面用 from-scratch numpy MLP 实现
- 数据来自 yfinance、FRED、Cboe 链等免费来源

## 适用场景

- 学习期权定价与 Greeks 的具体实现
- 复现波动率曲面拟合与 deep hedging 实验
- 研究 HRP 等组合构建方法并做回测

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L35: |Neural network vol surface|Two from-scratch numpy MLPs learn the SPY implied vol surface|real SPY chain, included|
> L36: |Deep hedging|A network learns to hedge a call spread, judged on tail risk|simulated paths|

## 星数曲线

```mermaid
xychart-beta
    title "davidalmeida90/quant-models 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 35 --> 45
    line [36, 37, 38, 39, 41, 42, 44, 44]
```

2026-12-03 36 → 2027-01-02 44（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `e58da9a13913` · [字段定义](../../DATASET.md)*
