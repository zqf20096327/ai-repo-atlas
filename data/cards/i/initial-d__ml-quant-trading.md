# initial-d/ml-quant-trading

⭐ 118 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/initial-d/ml-quant-trading) · [官网](https://initial-d.github.io/ml-quant-trading/) · 个人维护 · 中文 README

**PyTorch 多因子量化研究流水线：因子构建到成本感知回测**

面向横截面因子研究的可复现 PyTorch 研究栈：流水线覆盖数据、涨跌停/停牌掩码、213 个因子、模型打分（MLP/Transformer，含 IC/RankIC 损失）、组合构建与成本感知回测。明确声明自身为研究基线而非实盘交易系统，提供合成数据零配置演示（无需行情账户或 API key，CPU 笔记本约 30-90 秒跑完），并要求以可复现性契约留存运行证据，失败与阻塞结果同样记录。以 PyPI 包与源码安装提供，附 Colab 入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 213 个 mask-aware PyTorch 因子，含 Alpha101 风格因子与中性化模块
- 端到端路径：数据→掩码→因子→打分→组合权重→成本感知回测
- 四条数据路径：合成数据、AkShare、Baostock、yfinance
- 类型化组合决策适配器（asset_action/target_weight 等）

## 适用场景

- 在公开数据上复现 A 股横截面因子研究流程
- 无需行情账户即可跑通合成数据的完整研究流水线
- 为编码/量化 agent 提供可复现性基准挑战
- 教学与科研中展示因子到回测的完整工作流

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **A reproducible PyTorch research stack for cross-sectional factor research:
> L93: `ml-quant-trading` is a reproducible quant research baseline, not a live
> L50: data -> masks -> 213 factors -> model scores -> portfolio weights -> cost-aware backtest

## 星数曲线

```mermaid
xychart-beta
    title "initial-d/ml-quant-trading 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-11"]
    y-axis "stars" 106 --> 119
    line [107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 118]
```

2026-11-12 107 → 2026-12-11 118（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `87325625a1f1` · [字段定义](../../DATASET.md)*
