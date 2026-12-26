# Ap6pack/ai-day-trader-agent

⭐ 22 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Ap6pack/ai-day-trader-agent) · 个人维护

**基于 Claude Code 的日内交易助手：分析行情新闻并给出交易建议**

构建在 Claude Code 之上的日内交易助手：Claude 负责技术与情绪分析，通过 Robinhood MCP 工具操作账户。仓库自身提供不可跳过的下单守卫（Claude Code hook 校验每笔订单的硬性限额）、TypeSafe Jev 模型的新闻判断、记录每笔决策并按收盘价评分的交易日志、playbook 技能与独立运行的新闻机器人（默认 paper 模式）。实盘需显式双开关 opt-in，README 明确声明未经真实资金验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude Code hook 实现不可跳过的订单守卫与 review-only 默认模式
- Jev 模型对新闻标题打分（相关性/方向/重要性）并按新旧加权聚合
- 交易日志记录含放弃的决策，按收盘价回溯评分策略有效性
- 新闻机器人独立运行，默认仅 paper 账户，实盘需双环境变量 opt-in

## 适用场景

- 在 review-only 模式下让 Claude 扫描自选股并复盘其建议
- 用 Jev 新闻判断驱动的新闻机器人做 paper 交易练习
- 为日内交易策略建立带评分的决策日志

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: An intraday trading assistant built on Claude Code. Claude does the analysis and
> L10: - **Jev news judgments.** Each headline is scored by TypeSafe's Jev model for relevance,
> L17: - **A news bot** (`trader.newsbot`) that trades Alpaca's news stream on its own: Jev

## 星数曲线

```mermaid
xychart-beta
    title "Ap6pack/ai-day-trader-agent 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 18 --> 23
    line [21, 20, 19, 20, 22, 22]
```

2026-11-27 21 → 2026-12-26 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3f35640121ce` · [字段定义](../../DATASET.md)*
