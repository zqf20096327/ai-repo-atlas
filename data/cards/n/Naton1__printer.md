# Naton1/printer

⭐ 108 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Naton1/printer) · 个人维护

**自托管的长期自治 LLM 交易代理运行时，带风控与仪表盘**

Printer 运行以自然语言策略书（YAML mandate）驱动的 LLM 代理，长期会话式地研究市场、通过带风控检查的工具下单（股票/期权/加密经 Alpaca，预测市场经 Kalshi），并自行决定下次唤醒时间。每个会话有独立内存、虚拟持仓账本与仓位限制；代码级风控管理器在模型之外拦截超限订单；所有周期、工具调用与订单被记录并在 Web 仪表盘展示。支持模拟盘与实盘，实验性状态，macOS/Linux 运行，可用 Docker 沙箱部署。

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

- 代码级风控管理器：每笔订单先过仓位/亏损限制检查，模型不可绕过
- 会话级虚拟账本与经纪账户对账，多会话共存
- 可插拔代理 harness：OpenAI Responses API、Claude Agent SDK、Codex CLI 或脚本化 Python
- watcher/dream/ops monitor 后台代理负责唤醒、记忆维护与运行审查

## 适用场景

- 用自然语言策略书在模拟盘上试验 LLM 自主交易
- 让代理自主交易但用代码限制单会话最大仓位与亏损
- 在仪表盘回看每次代理决策、工具调用与订单记录

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: Printer runs LLM agents that trade stocks, options, and crypto through Alpaca and prediction markets through Kalshi.
> L25: - Each **cycle**, one agent gets the session's context (positions, market state, its own notes and memory), researc
> L29: - Agents run on pluggable **harnesses**: Printer's own loop on OpenAI's Responses API, the Claude Agent SDK, the Co

## 星数曲线

```mermaid
xychart-beta
    title "Naton1/printer 星数(近 12 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 44 --> 113
    line [49, 81, 87, 91, 95, 101, 103, 104, 106, 107, 108, 108]
```

2026-12-21 49 → 2027-01-02 108（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `fc5cdc59aadd` · [字段定义](../../DATASET.md)*
