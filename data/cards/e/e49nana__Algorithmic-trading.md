# e49nana/Algorithmic-trading

⭐ 52 · MQL5 · MIT · 推送 2026-12-30 · [GitHub](https://github.com/e49nana/Algorithmic-trading) · [官网](https://algosphere-quant.com) · 组织维护

**MT5 与 NinjaTrader 8 量化交易开源工具集**

面向 MetaTrader 5 和 NinjaTrader 8 平台的免费开源交易工具集合：包含 4 个 EA、3 个示例 EA、3 个指标、4 个脚本、10 个 MQL5 库、6 模块学习引擎，NinjaTrader 8 的 10 个指标与 5 个策略，以及 Python Monte Carlo 模块（42 个测试）。覆盖交易信号周边的风险与 prop-firm 规则、新闻过滤、走前学习（walk-forward）引擎、XAUUSD 剥头皮 EA 和 SMC 指标。付费产品在 MQL5 Market 出售，源码不在本仓库。安装方式为复制文件到平台目录后在编辑器中编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ASQ Learn 走前学习引擎：逐年训练+holdout 测试，含 96 候选模型的嵌套选择
- Python Monte Carlo 模块：权益曲线、破产风险、VaR、GBM 路径，向量化且可复现（seed）
- prop-firm 挑战监控器 ASQ_PropGuard，含 7 家机构预设
- CI 三个质量门：仓库检查、pytest/ruff、gitleaks 密钥扫描

## 适用场景

- 管理 prop-firm 挑战的回撤与利润目标
- 在 Strategy Tester 中做逐年走前回测研究
- 为 MT5/NinjaTrader 编写 EA 时复用风险与新闻过滤库
- 用 Python 模拟交易策略的回撤分布与破产概率

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L6: Free trading tools for **MetaTrader 5** and **NinjaTrader 8**: a scalping EA with its presets and Monte Carlo report
> L36: |`ASQ_Learn3.mq5` (folder `ASQ_Learn3/`)|ASQ Learn v3, research EA: a gradient-boosting model learned on the M5 his

## 星数曲线

```mermaid
xychart-beta
    title "e49nana/Algorithmic-trading 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 46 --> 53
    line [47, 48, 52, 52]
```

2026-12-09 47 → 2027-01-01 52（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `80778fd0a0d0` · [字段定义](../../DATASET.md)*
