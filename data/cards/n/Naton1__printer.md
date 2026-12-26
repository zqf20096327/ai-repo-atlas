# Naton1/printer

⭐ 101 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Naton1/printer) · 个人维护

**自托管运行时：运行带记忆与风控的 LLM 交易 Agent**

Printer 以 YAML 策略文件（自然语言授权+风险限额）驱动 LLM Agent 长期交易股票、期权、加密货币（经 Alpaca）与预测市场（经 Kalshi）。每个 session 持有独立虚拟账本与长期记忆，所有订单先经代码级风控管理器检查，watcher 可提前唤醒睡眠中的 session，dream agent 维护记忆，ops monitor 巡检全部 session。每次运行、工具调用与订单均记录并可在 Web 仪表盘查看。默认纸面交易，切换实盘需显式设置；作者声明为实验性研究项目，不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代码级风控管理器在每笔订单前检查持仓限额，每 session 独立账本并与券商对账
- Agent 经 Printer 的 MCP 服务器工具下单，支持自选下次唤醒时间
- 可插拔 harness：自研循环（OpenAI Responses API）、Claude Agent SDK、Codex CLI 或脚本化 Python 类
- 记录每次循环、工具调用与订单，Web 仪表盘展示并估算成本

## 适用场景

- 用自然语言写策略让 Agent 在纸面模式下自主研究并交易
- 同时运行多个交易 session 并在仪表盘集中监控持仓与盈亏
- 让 Agent 交易 Kalshi 预测市场
- 实盘前先用 dry-run 与纸面交易验证策略行为

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: Printer runs LLM agents that trade stocks, options, and crypto through Alpaca and prediction markets through Kalshi.
> L25: - Each **cycle**, one agent gets the session's context (positions, market state, its own notes and memory), researc
> L29: - Agents run on pluggable **harnesses**: Printer's own loop on OpenAI's Responses API, the Claude Agent SDK, the Co

## 星数曲线

```mermaid
xychart-beta
    title "Naton1/printer 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 44 --> 106
    line [49, 81, 87, 91, 95, 101]
```

2026-12-21 49 → 2026-12-26 101（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `df8812662cbb` · [字段定义](../../DATASET.md)*
