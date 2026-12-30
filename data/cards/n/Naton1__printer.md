# Naton1/printer

⭐ 106 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Naton1/printer) · 个人维护

**自托管的 LLM 自主交易 Agent 运行时：股票/期权/加密货币/预测市场**

以 YAML 策略文件（自然语言交易指令+风控限额）驱动的长会话 LLM Agent 系统：每个会话独立持仓账本与记忆，订单经代码实现的风控管理器审查，代理循环研究市场、经 MCP 工具下单并决定下次唤醒时间，watcher 与 dream 代理负责唤醒与记忆维护，全部运行记录可在 Web 面板查看。默认纸面交易，切换实盘需显式配置；无回测功能，作者声明其为实验性研究项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言策略（YAML mandate）驱动的长会话自主交易 Agent
- 代码级风控管理器与每会话独立虚拟账本，默认纸面交易
- 可插拔 harness：OpenAI Responses API、Claude Agent SDK、Codex CLI 或 Python 脚本
- 全部循环/工具调用/订单记录存档并在 Web 面板展示

## 适用场景

- 用自然语言定义策略，让 Agent 在纸面模式下自主研究并模拟交易
- 在共享券商账户上为多个会话隔离持仓与风险限额
- 通过面板回看每笔订单的决策过程与成本

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: Printer runs LLM agents that trade stocks, options, and crypto through Alpaca and prediction markets through Kalshi.
> L24: - A **strategy** is a YAML file with a mandate in plain language, the markets it trades, its model, and its risk li
> L29: - Agents run on pluggable **harnesses**: Printer's own loop on OpenAI's Responses API, the Claude Agent SDK, the Co

## 星数曲线

```mermaid
xychart-beta
    title "Naton1/printer 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 44 --> 111
    line [49, 81, 87, 91, 95, 101, 103, 104, 106]
```

2026-12-21 49 → 2026-12-30 106（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `15fd90468437` · [字段定义](../../DATASET.md)*
