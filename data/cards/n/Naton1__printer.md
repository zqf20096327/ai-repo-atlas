# Naton1/printer

⭐ 104 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Naton1/printer) · 个人维护

**自托管的自主 LLM 交易代理运行时，带风险管控与仪表盘**

Printer 通过 Alpaca 与 Kalshi 运行长生命周期的 LLM 交易代理会话：策略是自然语言写的交易指令加代码强制执行的风险限额，每个会话有独立虚拟持仓账本、长期记忆与自定唤醒周期。所有运行周期、工具调用与订单均有记录，可在网页仪表盘查看；支持 paper 与实盘模式，作者声明项目处于实验阶段，配置与内部结构频繁变动。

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

- 以代码强制执行的风险管理器拦截超限订单，每会话独立虚拟账本
- 可插拔代理运行方式：OpenAI Responses API 自有循环、Claude Agent SDK、Codex CLI 或脚本化 Python
- watcher 唤醒、dream 代理维护长期记忆、ops 监控巡检所有会话
- 网页仪表盘记录并展示每个周期、工具调用与订单

## 适用场景

- 用自然语言写策略并让代理自主执行模拟盘交易
- 在加密货币、期权、预测市场上试验 LLM 自主交易研究
- 同时运行多个会话并集中监控盈亏、持仓与成本

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: Printer runs LLM agents that trade stocks, options, and crypto through Alpaca and prediction markets through Kalshi.
> L25: - Each **cycle**, one agent gets the session's context (positions, market state, its own notes and memory), researc
> L29: - Agents run on pluggable **harnesses**: Printer's own loop on OpenAI's Responses API, the Claude Agent SDK, the Co

## 星数曲线

```mermaid
xychart-beta
    title "Naton1/printer 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 44 --> 108
    line [49, 81, 87, 91, 95, 101, 103]
```

2026-12-21 49 → 2026-12-27 103（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9a50180dcf44` · [字段定义](../../DATASET.md)*
