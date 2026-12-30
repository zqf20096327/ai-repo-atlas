# nautechsystems/nautilus_trader

⭐ 32,968 · Rust · LGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/nautechsystems/nautilus_trader) · [官网](https://nautilustrader.io) · 组织维护

**面向量化交易者的多资产多市场回测与实盘交易引擎**

以 Rust 为核心、Python 作为控制面（PyO3 绑定）的开源交易引擎，同一套策略与执行算法代码可在研究、确定性模拟与实盘执行间复用，减少部署偏差。通过模块化 adapter 接入任意 REST/WebSocket 交易所与数据源，已收录 Binance、Bybit、Interactive Brokers、Polymarket 等 20 余个集成。支持纳秒级历史数据的回测、高级订单类型与条件触发、Redis 状态持久化（可选），并可训练 AI 交易代理（RL/ES）。提供预编译 wheel，无需 Rust 工具链即可安装；项目处于 v2 过渡期，开发分支为 develop_v1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 16,214 位贡献者
- 涨星:近 1 天 **+116**(自 20261016 起算)
- 安装:pypi 包 `nautilus_trader` 月下载 353,140
- 平台:WINDOWS / MACOS / LINUX · 协议:—

## 能力要点

- Rust 原生确定性事件驱动运行时，Python 作控制面
- 同一策略代码横跨回测与实盘，含纳秒级历史数据回测
- 20+ 交易所/数据源模块化 adapter（CEX/DEX/传统市场/博彩）
- 支持训练 AI 交易代理（RL/ES）与高精度 128-bit 价格类型

## 适用场景

- 在加密货币交易所部署做市与跨市场策略
- 用历史 tick/订单簿数据做纳秒级确定性回测
- 接入 Interactive Brokers 交易股票、期货、期权
- 训练强化学习交易代理用于策略研究

## 场景标签

`金融量化` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L30: NautilusTrader is an open-source, production-grade, Rust-native engine for multi-asset,
> L63: - **AI Training**: Engine fast enough to train AI trading agents (RL/ES).
> L88: No Rust toolchain is required to install prebuilt wheels.

## 星数曲线

```mermaid
xychart-beta
    title "nautechsystems/nautilus_trader 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 31809 --> 33073
    line [31914, 31956, 31988, 32018, 32060, 32071, 32091, 32126, 32186, 32204, 32218, 32251, 32297, 32352, 32373, 32396, 32426, 32459, 32491, 32531, 32559, 32694, 32757, 32820, 32865, 32904, 32968]
```

2026-12-01 31,914 → 2026-12-30 32,968（+1,054）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `43e5a35683b0` · [字段定义](../../DATASET.md)*
