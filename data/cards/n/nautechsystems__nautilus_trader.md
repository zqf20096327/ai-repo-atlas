# nautechsystems/nautilus_trader

⭐ 32,091 · Rust · LGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/nautechsystems/nautilus_trader) · [官网](https://nautilustrader.io) · 组织维护

**面向交易者的 Rust 原生多资产回测与实盘交易引擎**

NautilusTrader 是开源的 Rust 原生交易引擎，覆盖研究、确定性回测模拟与实盘执行，采用统一的事件驱动架构；Python 通过 PyO3 绑定作为策略逻辑、配置与编排的控制层，也可完全用 Rust 编写交易系统。同一策略与执行算法代码可在回测与实盘运行，通过模块化适配器接入任何 REST/WebSocket 场所，当前集成涵盖 CEX/DEX 加密交易所、传统市场（外汇、股票、期货、期权）与博彩交易所。提供高级订单类型、多场所并发、Redis 状态持久化，并支持训练 RL/ES 交易 agent。预编译 wheel 无需 Rust 工具链，也可用 Cargo 从源码构建。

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

- Rust 核心 + Python 控制层的统一事件驱动架构，回测与实盘共用同一策略代码
- 模块化适配器集成 20+ 交易所/数据源（Binance、Bybit、Interactive Brokers、Databento 等）
- 纳秒级分辨率历史数据的确定性回测与多场所并发策略
- 引擎可用于训练 AI 交易 agent（RL/ES）

## 适用场景

- 对加密货币交易策略做纳秒级确定性回测后直接部署实盘
- 通过 Binance、Bybit、Interactive Brokers 等适配器接入多场所交易
- 训练强化学习/进化策略交易 agent
- 以 Rust 编写关键任务交易系统并以 Python 编排策略

## 场景标签

`金融量化` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L30: NautilusTrader is an open-source, production-grade, Rust-native engine for multi-asset,
> L34: event-driven architecture, with Python serving as the control plane for strategy logic,
> L63: - **AI Training**: Engine fast enough to train AI trading agents (RL/ES).

## 星数曲线

```mermaid
xychart-beta
    title "nautechsystems/nautilus_trader 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 30573 --> 32229
    line [30711, 31369, 31438, 31462, 31485, 31508, 31529, 31558, 31597, 31636, 31667, 31686, 31710, 31726, 31745, 31765, 31820, 31844, 31867, 31882, 31914, 31956, 31988, 32018, 32060, 32071, 32091]
```

2026-11-07 30,711 → 2026-12-07 32,091（+1,380）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c0f85b84d7cf` · [字段定义](../../DATASET.md)*
