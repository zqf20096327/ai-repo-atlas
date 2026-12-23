# naimkatiman/tradeclaw

⭐ 46 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/naimkatiman/tradeclaw) · [官网](https://tradeclaw.win) · 个人维护 · 中文 README

**自托管交易信号研究终端：公开可审计的信号账本**

自托管的交易信号研究终端：多时间框架 TA 引擎（RSI/MACD/EMA/BB/Stoch/ADX）生成 BUY/SELL 信号并记录进可检查的 PostgreSQL 账本，账本按建模手续费与滑点做成本调整后公开每条结果，公开统计显示净期望为负。附带信号审计 CLI（对 Telegram 频道或 CSV 呼叫在真实价格上重放、标记缺失止损/事后编辑/删帖）、回测 UI、可选的默认关闭的模拟/测试网执行、Telegram/Discord 提醒。Next.js + PostgreSQL monorepo，MIT 许可，提供托管站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 公开信号账本带 CSV/JSON 导出，成本调整后逐行公开（含亏损结果）
- signal-audit CLI 重放任意 Telegram 频道或 CSV 呼叫，无需密钥、支持 --demo
- TA 引擎覆盖 RSI/MACD/EMA/BB/Stoch/ADX/Volume，多种策略预设
- 可选执行默认禁用（fail-closed），需 90 天成本调整证据门

## 适用场景

- 付费前审计某个 Telegram 信号频道的真实表现
- 自托管运行交易信号研究终端并查看公开记录
- 对预注册策略做回测与成本建模研究

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L65: - A Next.js + PostgreSQL monorepo you can inspect or self-host
> L184:   → ta-engine.ts (RSI, MACD, EMA, BB, Stoch, ADX, Volume)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f6ac48beb04e` · [字段定义](../../DATASET.md)*
