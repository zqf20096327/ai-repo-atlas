# naimkatiman/tradeclaw

⭐ 47 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/naimkatiman/tradeclaw) · [官网](https://tradeclaw.win) · 个人维护 · 中文 README

**自托管交易信号研究终端：公开成本调整后的信号账本**

自托管的交易信号研究与审计工具：TA 引擎生成 BUY/SELL 信号并记录到可检视的 PostgreSQL 账本，公布成本调整后的完整结果（含亏损）。支持多周期技术指标（RSI/MACD/EMA/BB/Stoch/ADX）、回测 UI、可选的 fail-closed 模拟执行，以及信号审计 CLI——可对任意 Telegram 频道或 CSV 呼叫按真实价格重放并计算跟随者实际成本后收益。面向量化交易研究者与信号频道核查者。Next.js + PostgreSQL monorepo，MIT 许可，托管版免费、不售付费信号订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 公开成本调整后的信号账本，CSV/JSON 导出与来源溯源端点
- signal-audit CLI 对 Telegram 频道/CSV 呼叫重放并标记缺失止损、事后编辑、删除帖
- 预注册研究档案，包括被否决策略的记录与研究 owner 决策流程脚本
- 可选模拟执行默认禁用，需通过 90 天成本调整证据门控

## 适用场景

- 付费前核查某个信号频道的真实成本后表现
- 自托管运行自己的信号研究终端并公开记录
- 在回测 UI 中比较不同策略预设的表现

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: TradeClaw is a self-hostable research terminal for BUY/SELL signals, an inspectable PostgreSQL ledger, and the publ
> L66: - A Next.js + PostgreSQL monorepo you can inspect or self-host
> L185:   → ta-engine.ts (RSI, MACD, EMA, BB, Stoch, ADX, Volume)

## 星数曲线

```mermaid
xychart-beta
    title "naimkatiman/tradeclaw 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-20", "2026-12-31", "2027-01-01"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-12-03 44 → 2027-01-01 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a118ed8bbd56` · [字段定义](../../DATASET.md)*
