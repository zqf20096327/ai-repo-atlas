# naimkatiman/tradeclaw

⭐ 46 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/naimkatiman/tradeclaw) · [官网](https://tradeclaw.win) · 个人维护

**自托管交易信号研究终端：公开成本调整后的信号台账**

自托管的交易研究终端：用 RSI/MACD/EMA/布林带等多指标 TA 引擎生成 BUY/SELL 信号，写入可查的 PostgreSQL 信号台账并公开成本调整后的净结果（README 公布的平均净期望为负）。附带信号审计工具，可回放任意 Telegram 频道或 CSV 呼叫在真实价格下的 follower 实际表现；含回测 UI、预注册研究存档、可选默认关闭的 paper/testnet 执行与 Telegram 告警。面向自托管部署的研究者与交易者，Next.js + PostgreSQL monorepo，MIT 许可。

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

- 公开成本调整后的信号台账，含 CSV/JSON 导出
- signal-audit 工具回放 Telegram 频道呼叫，识别缺失止损、延迟入场、事后编辑等
- TA 引擎支持 RSI/MACD/EMA/BB/Stoch/ADX/Volume 与 HMM regime 等策略预设
- 执行默认关闭（EXECUTION_MODE=disabled），广播受 90 天成本证据门控

## 适用场景

- 付费订阅信号频道前先审计其历史呼叫的真实成本后表现
- 自托管一套可查证的交易信号研究与记录系统
- 在回测 UI 中比较多种策略预设的表现

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: TradeClaw is a self-hostable research terminal for BUY/SELL signals, an inspectable PostgreSQL ledger, and the publ
> L183: API request → getTrackedSignals() → generateSignalsFromTA()
> L189: Signals are generated as a side effect of API requests unless you schedule `/api/cron/*`. The TA engine runs insid

## 星数曲线

```mermaid
xychart-beta
    title "naimkatiman/tradeclaw 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-20", "2026-12-23"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 46]
```

2026-11-24 44 → 2026-12-23 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `eda046953ffa` · [字段定义](../../DATASET.md)*
