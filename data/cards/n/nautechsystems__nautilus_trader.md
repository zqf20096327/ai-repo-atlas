# nautechsystems/nautilus_trader

⭐ 32,968 · Rust · LGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/nautechsystems/nautilus_trader) · [官网](https://nautilustrader.io) · 组织维护

**面向交易者的多资产 Rust 原生算法交易引擎**

开源的 Rust 原生多资产、多场所交易系统引擎，同一事件驱动架构覆盖研究、确定性回测模拟与实盘执行；Python 作为策略逻辑、配置与编排的控制平面，也可完全用 Rust 编写交易系统。通过模块化 adapter 接入任何 REST API 或 WebSocket 数据源，已有加密货币 CEX/DEX、外汇、股票、期货、期权与博彩交易所等集成。支持 PyPI 预编译 wheel 安装（无需 Rust 工具链），项目处于 v2 迁移期，v1 仅接受关键安全补丁。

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

- Rust 核心 + PyO3 Python 绑定，研究/回测/实盘共用同一架构
- 模块化 adapter 接入 20+ 交易所与数据提供商（Binance、Bybit、Interactive Brokers、Databento 等）
- 纳秒级分辨率的回测：多场所、多策略同时运行，支持订单簿/tick/bar 数据
- README 声明引擎可用于训练 AI 交易智能体（RL/ES）

## 适用场景

- 在同一套策略代码上完成回测研究与实盘部署
- 跨多个交易所同时运行做市或跨所策略
- 为 RL/ES 强化学习智能体训练提供快速回测环境
- 接入加密货币、外汇、股票、期货、期权等多类资产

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 31809 --> 33073
    line [31914, 31956, 31988, 32018, 32060, 32071, 32091, 32126, 32186, 32204, 32218, 32251, 32297, 32352, 32373, 32396, 32426, 32459, 32491, 32531, 32559, 32694, 32757, 32820, 32865, 32904, 32968]
```

2026-12-01 31,914 → 2026-12-30 32,968（+1,054）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8c06e46dcb8d` · [字段定义](../../DATASET.md)*
