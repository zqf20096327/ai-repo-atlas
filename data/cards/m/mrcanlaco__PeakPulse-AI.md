# mrcanlaco/PeakPulse-AI

⭐ 97 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mrcanlaco/PeakPulse-AI) · [官网](https://pulse.freqpilot.dev) · 个人维护 · 中文 README

**实时金融衍生品市场异常检测与时序 ML 雷达系统**

面向加密货币衍生品市场的实时监控平台：采集 Binance Futures 的 OHLCV、资金费率、持仓量、Taker 成交量比等 Point-in-Time 数据存入 DuckDB，用冻结的 ML bundle 打分识别过热与反转形态，并通过 Telegram 与 Web Dashboard（React + Vite）分发信号。采用两层架构：Fibo Short 主引擎发可执行信号，V3.1 Radar 层仅在界面展示；强调 Human-in-the-loop、非托管、不自动下单，ExecutionEngine 处于锁定状态。提供 Docker Compose 部署与 Windows/Linux 运行脚本。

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

- 24/7 扫描 Binance Futures 数百交易对的 5 分钟周期实时检测
- Walk-Forward 验证、embargo、as-of join、checksum 与 fail-closed serving 机制
- 冻结模型 bundle（SHA-256 校验）+ 校准器才允许 live 报警
- Docker Compose 一键部署，Windows/Linux 脚本与自恢复 Supervisor

## 适用场景

- 监控加密合约市场的资金费率与持仓量异常
- 接收带入场/止损/止盈计划的 Telegram 信号并人工决策
- 部署在 VPS 上 24 小时运行市场雷达与仪表盘

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L72: - 🔍 **Live Scanner Daemon (24/7):** Tự động quét theo thời gian thực hàng trăm cặp giao dịch Binance Futures theo c
> L75: - 🤖 **Machine Learning & Self-Learning Daemon:**
> L111: 1. **Tầng 1 — Quét Quá nhiệt & Lưu trữ (V3.1 ML Radar):** Quét nến OHLCV 5m, Open Interest, Funding Rate, Taker Vo

## 星数曲线

```mermaid
xychart-beta
    title "mrcanlaco/PeakPulse-AI 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 95 --> 99
    line [97, 98, 97, 98, 97, 96, 97, 97]
```

2026-11-02 97 → 2026-12-05 97（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ab59d084df0b` · [字段定义](../../DATASET.md)*
