# Naton1/printer

⭐ 108 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Naton1/printer) · 个人维护

**自托管的 LLM 交易 agent 运行时，带风控与记录面板**

Printer 以 YAML 策略文件定义自然语言交易指令，运行长驻的 LLM agent 会话：agent 通过 MCP 工具研究市场、下单，每次订单先经代码级风险管理器校验仓位与亏损上限，各会话在共享券商账户上维护独立虚拟账本。系统记录每轮运行、工具调用与订单，在 Web 面板展示，并支持 watcher 唤醒、记忆维护与运维监控。要求 macOS/Linux、uv、Alpaca 或 Kalshi 账户与模型登录；默认纸面交易，实验性状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代码级风险管理器在模型外校验每笔订单（仓位、订单大小、亏损上限）
- 每会话独立虚拟账本并与券商对账，全程记录运行、工具调用与订单
- 可插拔 agent harness：自研循环、Claude Agent SDK、Codex CLI 或脚本类
- Web 面板展示会话、watcher、长期记忆与成本估算

## 适用场景

- 用自然语言策略让 agent 在 Alpaca 纸面账户上交易股票、期权与加密货币
- 在 Kalshi 预测市场上以模拟撮合运行预测市场策略
- 通过面板审计每个 agent 会话的决策、订单与成本

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: Printer runs LLM agents that trade stocks, options, and crypto through Alpaca and prediction markets through Kalshi.
> L24: - A **strategy** is a YAML file with a mandate in plain language, the markets it trades, its model, and its risk li
> L29: - Agents run on pluggable **harnesses**: Printer's own loop on OpenAI's Responses API, the Claude Agent SDK, the Co

## 星数曲线

```mermaid
xychart-beta
    title "Naton1/printer 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 44 --> 113
    line [49, 81, 87, 91, 95, 101, 103, 104, 106, 107, 108]
```

2026-12-21 49 → 2027-01-01 108（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `c7a4a6bbb00b` · [字段定义](../../DATASET.md)*
