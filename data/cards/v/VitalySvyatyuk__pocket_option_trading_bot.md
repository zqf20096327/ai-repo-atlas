# VitalySvyatyuk/pocket_option_trading_bot

⭐ 153 · Python · 推送 2026-12-24 · [GitHub](https://github.com/VitalySvyatyuk/pocket_option_trading_bot) · [官网](https://policensor.com/pocket-option-bot/) · 个人维护

**Pocket Option 二元期权交易机器人与历史回测脚本**

面向 Pocket Option 二元期权平台的自动化交易工具，提供 Windows 打包应用与 Python 源码两条路径：Windows 版 v2.18 提供 6 种策略（均线交叉、PSAR、Vortex、Marubozu、CCI、布林带）加 RSI/Supertrend 过滤与 Martingale 仓位控制；Python 脚本包括指标 bot、Random Forest 模型 bot 与基于 CSV/yfinance 的历史回测，浏览器脚本从 Chrome 读取行情并可下单。v2 为付费（30 美元/30 天，试用每日 10 笔限制），README 全篇强调高风险、不保证盈利，建议先在 demo 账户使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows 打包版提供 6 种策略与 RSI/Supertrend 过滤器
- Python 源码含指标 bot、Random Forest bot 与回测脚本
- 支持历史 CSV 回测与 yfinance 行情数据
- v1 Windows 版免费，v2 为付费订阅

## 适用场景

- 在历史 K 线数据上测试期权策略表现
- 在 demo 账户上自动化运行指标或 ML 策略
- 查看并修改 Python 源码以研究策略逻辑

## 场景标签

`浏览器自动化` `金融量化` · 领域:效率与自动化

## 证据(README 行号)

> L45: From the repository root, create a virtual environment and install the base dependencies. The indicator, machine-le
> L56: |po_bot_ml.py|Run the Random Forest bot|`scikit-learn`|

## 星数曲线

```mermaid
xychart-beta
    title "VitalySvyatyuk/pocket_option_trading_bot 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 152 --> 154
    line [153, 153]
```

2026-12-25 153 → 2026-12-26 153（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5e58a60ba554` · [字段定义](../../DATASET.md)*
