# naimkatiman/tradeclaw

⭐ 46 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/naimkatiman/tradeclaw) · [官网](https://tradeclaw.win) · 个人维护

**自托管交易信号研究终端：公开可查的成本调整后信号台账**

自托管的 BUY/SELL 信号研究终端，核心是可查验的 PostgreSQL 信号台账：对自身的每条信号按建模费用与滑点做成本调整后公开结果（README 公布的净期望为负）。机制上包含多时间框架 TA 引擎（RSI/MACD/EMA/BB/Stoch/ADX）、回测 UI、默认关闭的 paper/testnet 执行、Telegram 频道信号审计 CLI，以及预注册研究台账（含被否决策略）。技术栈 Next.js + PostgreSQL monorepo，MIT 许可，提供托管站点与 Docker 自托管。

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

- 公开成本调整后的信号台账，自身信号净期望为负仍逐行发布
- 信号审计 CLI 可回放任意 Telegram 频道或 CSV 的调用，识别缺失止损、事后编辑与删除帖
- TA 引擎支持 RSI/MACD/EMA/BB/Stoch/ADX/Volume 与多种策略预设
- 执行路径默认 fail-closed（EXECUTION_MODE=disabled），需 90 天证据门禁

## 适用场景

- 付费前审计某个交易信号频道的真实历史表现
- 自托管一套信号生成与研究记录系统
- 在建模成本后检验策略是否仍有期望收益

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: TradeClaw is a self-hostable research terminal for BUY/SELL signals, an inspectable PostgreSQL ledger, and the publ
> L185:   → ta-engine.ts (RSI, MACD, EMA, BB, Stoch, ADX, Volume)
> L190: Signals are generated as a side effect of API requests unless you schedule `/api/cron/*`. The TA engine runs insid

## 星数曲线

```mermaid
xychart-beta
    title "naimkatiman/tradeclaw 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-20", "2026-12-24"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 46]
```

2026-11-25 44 → 2026-12-24 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b795dd243678` · [字段定义](../../DATASET.md)*
