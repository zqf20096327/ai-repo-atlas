# DoRmAmMu1997/My-Algo-Trading-Code

⭐ 25 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/DoRmAmMu1997/My-Algo-Trading-Code) · 个人维护

**印度指数期权多策略量化交易套件，含可选 AI 交易 agent**

面向印度 NIFTY/BANKNIFTY/FINNIFTY 指数期权的 Python 交易系统：通过 Dhan API 下载分钟级行情数据，对约 28 个策略（Renko、EMA、CPR、ORB 等）做回测，并以多线程运行器在盘中并行执行。默认全部走模拟盘，实盘需全局与策略级双开关同时打开。支持 Kotak、Zerodha 等 6 家券商的统一接口，内置成交确认、每日最大亏损熔断、Telegram 通知与 Google Sheets 记账。另含两个可选启用的 AI agent（Claude 与 Codex），默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ~28 个核心策略共用一套行情、订单与熔断管路，多线程并行运行
- 6 家券商（Kotak/Shoonya/Flattrade/Dhan/Zerodha/mStock）统一接口，默认模拟盘
- 可选 Claude SL-Hunting agent 与 Codex CPR agent，仅接受或否决主机策略的候选信号
- Telegram 进出场通知、只读浏览器面板、日终盈亏写入 Google Sheets

## 适用场景

- 在投入真金白银前并排纸面测试多个日内期权策略
- 作为多线程交易运行器的 Python 实现参考（行情共享、券商抽象、订单核对）
- 接入印度券商实现受双重开关保护的实盘执行

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: - **~28 core strategies** (Renko, EMA, Heikin-Ashi, CPR family, Supertrend, ORB, hedged puts, long strangle, a regi
> L95: - An **optional, opt-in LLM trading agent** — the "SL Hunting AI Agent" — a Claude agent that trades a discretionar
> L97: - An optional **CPR Codex AI Agent** running the **Trend-Day Rider**: a backtested host gate flags midday trend-day

## 星数曲线

```mermaid
xychart-beta
    title "DoRmAmMu1997/My-Algo-Trading-Code 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-30", "2026-12-09", "2026-12-14", "2026-12-19"]
    y-axis "stars" 19 --> 26
    line [20, 22, 23, 24, 25, 25]
```

2026-11-20 20 → 2026-12-19 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `81b03bb4f41e` · [字段定义](../../DATASET.md)*
