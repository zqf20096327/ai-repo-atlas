# nautechsystems/nautilus_trader

⭐ 31,956 · Rust · LGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/nautechsystems/nautilus_trader) · [官网](https://nautilustrader.io) · 组织维护

**多资产多场所的 Rust 原生事件驱动交易引擎**

NautilusTrader 是开源的 Rust 原生交易系统引擎，覆盖研究、确定性回测模拟与实盘执行，采用事件驱动架构，Python 作为控制平面负责策略逻辑、配置与编排，也可全 Rust 编写。通过模块化 adapter 接入任何 REST/WebSocket 场所，已覆盖 CEX/DEX 加密交易所、外汇/股票/期货/期权等传统市场与博彩交易所。同一策略与执行算法代码可在回测与实盘间复用；支持可选 Redis 状态持久化、128/64 位两种精度模式；预编译 wheel 安装无需 Rust 工具链。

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

- 同一策略代码跨回测与实盘运行，减少部署差异
- 模块化 adapter 接入 REST/WebSocket 场所（Binance、Interactive Brokers、dYdX 等 20+ 集成）
- 历史 tick/bar/订单簿数据的纳秒级精度多场所回测
- 声明可用于训练 AI 交易 agent（RL/ES）

## 适用场景

- 加密交易所的做市与跨场所量化策略交易
- 用历史数据做纳秒级精度的策略回测研究
- 训练强化学习交易 agent 并对接实盘执行

## 场景标签

`金融量化` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L30: NautilusTrader is an open-source, production-grade, Rust-native engine for multi-asset,
> L34: event-driven architecture, with Python serving as the control plane for strategy logic,
> L63: - **AI Training**: Engine fast enough to train AI trading agents (RL/ES).

## 星数曲线

```mermaid
xychart-beta
    title "nautechsystems/nautilus_trader 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 30587 --> 32080
    line [31038, 31074, 31102, 31135, 30711, 31369, 31438, 31462, 31485, 31508, 31529, 31558, 31597, 31636, 31667, 31686, 31710, 31726, 31745, 31765, 31820, 31844, 31867, 31882, 31914, 31956]
```

2026-10-30 31,038 → 2026-12-02 31,956（+918）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `c41e7796accc` · [字段定义](../../DATASET.md)*
