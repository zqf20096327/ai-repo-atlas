# nautechsystems/nautilus_trader

⭐ 33,058 · Rust · LGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/nautechsystems/nautilus_trader) · [官网](https://nautilustrader.io) · 组织维护

**面向量化交易者的多资产事件驱动回测与实盘引擎**

以 Rust 为核心、Python 作控制面的开源交易系统引擎，覆盖研究、确定性回测模拟与实盘执行。同一套策略与执行算法代码可在回测与实盘间复用，通过模块化适配器接入任意 REST API 或 WebSocket 行情的交易所与数据商（加密 CEX/DEX、外汇、股票、期货、期权、博彩交易所）。回测支持纳秒级历史 tick/订单簿数据；提供 PyO3 Python 绑定与预编译 wheel，无需 Rust 工具链即可安装；官方声明项目仍在活跃开发，版本间可能出现破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- Rust 核心 + Python 控制面，PyO3 绑定与预编译 wheel 安装
- 同一策略代码跨回测与实盘运行，确定性事件驱动架构
- 20+ 交易所/数据商适配器（Binance、Bybit、IB、Polymarket 等）
- README 声明引擎可用于训练 AI 交易 agent（RL/ES）

## 适用场景

- 在历史纳秒级行情数据上回测多策略多市场组合
- 将研究阶段的策略部署到加密所或券商实盘
- 为强化学习训练高频交易 agent 提供仿真环境
- 通过适配器接入自建的 REST/WebSocket 数据源

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L30: NautilusTrader is an open-source, production-grade, Rust-native engine for multi-asset,
> L34: event-driven architecture, with Python serving as the control plane for strategy logic,
> L63: - **AI Training**: Engine fast enough to train AI trading agents (RL/ES).

## 星数曲线

```mermaid
xychart-beta
    title "nautechsystems/nautilus_trader 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31918 --> 33127
    line [32018, 32060, 32071, 32091, 32126, 32186, 32204, 32218, 32251, 32297, 32352, 32373, 32396, 32426, 32459, 32491, 32531, 32559, 32694, 32757, 32820, 32865, 32904, 32968, 33008, 33027, 33027]
```

2026-12-04 32,018 → 2027-01-02 33,027（+1,009）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `98a9f2adada0` · [字段定义](../../DATASET.md)*
