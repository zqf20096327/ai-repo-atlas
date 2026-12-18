# yyexee/stocks-agent

⭐ 103 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yyexee/stocks-agent) · 个人维护 · 中文 README

**美股 LLM 交易智能体的基准测试与排行榜工具包**

面向美股的 LLM 交易智能体基准与排行榜：新闻按发布分钟级回放、订单于下一开盘成交，提供 2020 崩盘、2022 熊市与 2026 三个冻结市场用于可复现评测，每次运行带前视偏差检查。同一软件包也是一组交易智能体，检查宏观日历、VIX 与经核验新闻后下单，默认纸面交易并按 SPY 排名；另有仪表盘、CLI、MCP 服务器与 Python 研究接口，中英双语。授权新闻头条不分发，需自备 SEC 8-K、新闻 API key 或 CSV。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分钟级新闻回放的回测机制，每运行附带前视检查
- 三个冻结市场（2020/2022/2026）与公开 LLM 排行榜
- 四种使用入口：仪表盘、CLI、MCP（Claude/Codex/Gemini）、Python
- 默认纸面交易模式，实盘需三个显式开关

## 适用场景

- 研究 LLM 交易智能体并提交结果到公开排行榜
- 在无未来信息泄漏的冻结市场上做新闻驱动回测
- 纸面交易并每日对照 SPY 排名策略
- 通过 MCP 让 Claude/Codex/Gemini 把自然语言策略写成代码并测试

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L3: Risk-Aware Trading Agents · 风险感知交易智能体: a benchmark and leaderboard for LLM trading agents with news replayed by the 
> L6: ## A benchmark for LLM trading agents, with news replayed by the minute it was published
> L57: - You **study LLM trading agents** and need data and a setup that others can repeat: three frozen markets (the 2020

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/stocks-agent 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-16 9 → 2026-12-18 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e2c686ce1195` · [字段定义](../../DATASET.md)*
