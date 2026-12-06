# nautechsystems/nautilus_trader

⭐ 32,071 · Rust · LGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/nautechsystems/nautilus_trader) · [官网](https://nautilustrader.io) · 组织维护

**Rust 原生多资产算法交易引擎，Python 作控制平面**

开源、生产级、Rust 原生的多资产多场所交易系统引擎，覆盖研究、确定性回测模拟与实时执行，统一于确定性事件驱动架构；Rust 核心负责性能与类型安全，Python（经 PyO3 绑定）承担策略逻辑、配置与编排，策略代码可在回测与实期间复用。通过模块化适配器接入任何 REST API 或 WebSocket 数据源，内置约 20 余个交易所与数据商集成（CEX/DEX、外汇/股票/期货/期权、博彩交易所）。通过 PyPI 预编译 wheel 安装，无需 Rust 工具链，支持 Docker 部署；v2 过渡期 v1 仅在 develop_v1 分支做安全回补。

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

- Rust 核心事件驱动运行时，Python 作为控制平面（PyO3 绑定）
- 同一套策略代码可在回测与实时执行环境运行
- 约 20 个交易所/数据商适配器：Binance、Bybit、Interactive Brokers、dYdX、Polymarket 等
- 支持纳秒级历史数据回测与 AI 交易智能体训练（RL/ES）

## 适用场景

- 在加密货币交易所部署做市与跨场所策略
- 用历史 tick/订单簿数据做纳秒级回测研究
- 训练强化学习交易智能体
- 通过适配器接入券商（如 Interactive Brokers）执行交易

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
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 30575 --> 32207
    line [30711, 31369, 31438, 31462, 31485, 31508, 31529, 31558, 31597, 31636, 31667, 31686, 31710, 31726, 31745, 31765, 31820, 31844, 31867, 31882, 31914, 31956, 31988, 32018, 32060, 32071]
```

2026-11-06 30,711 → 2026-12-06 32,071（+1,360）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ad3ccf973619` · [字段定义](../../DATASET.md)*
