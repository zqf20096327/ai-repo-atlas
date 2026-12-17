# jackson-cmd/risk-aware-trading-agents

⭐ 557 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/jackson-cmd/risk-aware-trading-agents) · [官网](https://jackson-cmd.github.io/risk-aware-trading-agents/) · 个人维护 · 中文 README

**面向美股交易者的防未来函数 LLM 交易智能体与回测基准**

既是 LLM 交易智能体基准（rta-bench-1 排行榜），也是一套美股交易智能体：新闻按发布分钟回放、订单在下一开盘成交，含 2020/2022/2026 冻结市场，每次运行做 look-ahead 检查。智能体遵循可读规则（VIX 市况、宏观日历、30% 现金下限、交叉验证新闻），确定性风控器对每笔订单终审。默认纸面模式，实盘需三次显式开关；授权新闻不随包分发，需自带 SEC 8-K、新闻 API 或 CSV。提供 CLI、Web 面板、MCP 服务器与 Python 接口，英文中文双语。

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

- 新闻按发布分钟回放、订单次开盘成交、每次运行带 look-ahead 检查
- 公开 LLM 交易智能体排行榜 rta-bench-1 与三个冻结市场（价格/VIX/新闻）
- 四智能体检查市场/日历/公司/新闻，确定性风控器终审每笔订单
- 通过 MCP 接入 Claude/Codex/Gemini，支持 10 家券商纸面与实盘交易

## 适用场景

- 对美股策略做无法偷看未来新闻的回测
- 用自然语言描述策略让 Claude/Codex/Gemini 写码并测试
- 在多家券商上先纸面交易并每日对标 SPY
- 为 LLM 交易智能体研究复现实验并提交排行榜

## 场景标签

`金融量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: Risk-Aware Trading Agents · 风险感知交易智能体: a benchmark and leaderboard for LLM trading agents with news replayed by the 
> L5: Most news backtests join headlines to prices by calendar date, so a headline published after the close is traded at 
> L7: **The same package is also a set of AI trading agents for US stocks that check the macro calendar, the fear index an

## 星数曲线

```mermaid
xychart-beta
    title "jackson-cmd/risk-aware-trading-agents 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 192 --> 590
    line [225, 242, 286, 342, 368, 424, 471, 480, 483, 484, 497, 503, 512, 519, 524, 528, 534, 540, 544, 549, 550, 552, 553, 555, 557]
```

2026-11-18 225 → 2026-12-17 557（+332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `08a58adf8085` · [字段定义](../../DATASET.md)*
