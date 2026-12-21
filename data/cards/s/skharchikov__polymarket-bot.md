# skharchikov/polymarket-bot

⭐ 41 · Rust · 推送 2026-12-20 · [GitHub](https://github.com/skharchikov/polymarket-bot) · [官网](https://t.me/Polymarket_rs_bot) · 个人维护

**Polymarket 预测市场的 ML+LLM 信号交易机器人**

由 Cargo workspace 组成的两个独立 Rust 交易机器人：trading-bot 基于 XGBoost/LightGBM 集成、LLM 共识与贝叶斯更新生成交易信号，copy-trading-bot 每分钟轮询 Polymarket 排行榜并镜像头部交易员下单。共用 PostgreSQL 与共享库，各自带 Telegram 接口用于下单通知、组合统计与 Brier 分数查询。通过 Docker Compose 启动 6 个服务（含 model-server、Prometheus、Grafana）。README 声明仅供研究学习，不建议投入真实资金，止损失效默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- XGBoost+LightGBM+HistGBM+ExtraTrees+RF stacking 集成，Rust 端可用纯 Rust XGBoost 独立运行
- 每 24 小时用约 3000 个已结算市场与自有订单（3 倍权重）重训模型
- WebSocket 实时监控 3%+ 价格波动并触发即时重估
- 三策略并行（激进/平衡/保守）独立资金池，Kelly 分数仓位管理

## 适用场景

- 对 Polymarket 预测市场做 ML 信号研究与实验
- 通过 Telegram 查看组合统计、持仓与 Brier 分数
- 跟随排行榜头部交易员的复制交易

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: A Cargo workspace containing two independent Rust trading bots for Polymarket prediction markets, backed by a shared
> L43: 3. **XGBoost ensemble** — scores markets via local pure-Rust XGBoost or Python sidecar (XGBoost + LightGBM + HistGB
> L177: |`LLM_MODEL`|`gpt-4o`|LLM model for news assessment fallback|

## 星数曲线

```mermaid
xychart-beta
    title "skharchikov/polymarket-bot 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-22 41 → 2026-12-21 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `82d07082f115` · [字段定义](../../DATASET.md)*
