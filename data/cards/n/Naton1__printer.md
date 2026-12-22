# Naton1/printer

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Naton1/printer) · 个人维护

**自托管 LLM 交易 agent 运行时：带风控、记忆与仪表盘**

以长会话（session）形式运行 LLM 交易 agent：策略是 YAML 中的自然语言授权书，agent 每个周期研究市场、通过 MCP 工具下单并决定下次唤醒时间；每笔订单先经代码级风控管理器，每个会话维护独立虚拟持仓账本并与券商对账。内置 watcher 提前唤醒、dream agent 维护长期记忆、ops monitor 巡检、Web 仪表盘记录每次运行/工具调用/订单。支持 Alpaca 的股票/期权/加密货币纸面与实盘交易及 Kalshi 预测市场；需 macOS/Linux 或 WSL2，依赖 uv 与券商/模型账号。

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

- 自然语言 YAML 策略 → 长会话 agent，自管唤醒节奏与长期记忆
- 代码级风控管理器与每会话独立虚拟账本，与券商对账
- 全部运行记录（周期、工具调用、订单）可在 Web 仪表盘查看
- 可插拔 harness：自研循环、Claude Agent SDK、Codex CLI、脚本 Python 类

## 适用场景

- 用自然语言策略让 LLM agent 自主执行纸面交易验证想法
- 给每个 agent 设独立仓位限额后接入真实券商账户
- 在仪表盘集中审计多个交易会话的决策与订单记录

## 场景标签

`金融量化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Printer runs LLM agents that trade stocks, options, and crypto through Alpaca and prediction markets through Kalshi.
> L24: - Each **cycle**, one agent gets the session's context (positions, market state, its own notes and memory), researc
> L28: - Agents run on pluggable **harnesses**: Printer's own loop on OpenAI's Responses API, the Claude Agent SDK, the Co

## 星数曲线

```mermaid
xychart-beta
    title "Naton1/printer 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 46 --> 84
    line [49, 81]
```

2026-12-21 49 → 2026-12-22 81（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `eb16823f1ffa` · [字段定义](../../DATASET.md)*
