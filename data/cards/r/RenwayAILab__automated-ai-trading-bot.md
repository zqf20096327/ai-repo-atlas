# RenwayAILab/automated-ai-trading-bot

⭐ 11 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/RenwayAILab/automated-ai-trading-bot) · 组织维护

**个人投资者用 Claude Code 在 Robinhood 上自动执行交易策略的模板**

从真实部署中提取的交易系统模板：通过 Robinhood 官方 Agentic Trading MCP 服务器下单，在同一账户内运行动量（模型研究驱动）与摆动（纯机械信号）两条策略，外加共享的风控安全网。核心机制是定时触发的 Claude Code 会话按 tasks/ 下规格文件执行筛选、写论点与下单，下游仓位计算与买卖门槛由确定性 Python 脚本把关；默认 dry_run，需人工改配置才能实盘。依赖 Claude Pro 订阅，支持 macOS/Windows 本地调度或云端例行任务部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双策略共账运行：动量（新闻研究论点）+ 摆动（机械突破信号），共享仓位表与风控
- 默认 dry_run，实盘开关需人工修改配置文件
- 机械可审计的风控：止损/止盈数学、黑名单、日/周亏损熔断、跨策略 wash-sale 锁
- Claude Code 会话+规格文件架构，无编排进程，状态存于磁盘

## 适用场景

- 在 Robinhood 账户上让 AI 定时筛选并按规则执行股票交易
- 先以 paper/dry_run 模式验证策略再考虑实盘
- 基于该模板添加自己的策略 sleeve

## 场景标签

`编码 Agent` `金融量化` · 领域:编码与开发

## 证据(README 行号)

> L16: An AI trading system built to run cheap and fully on its own, trading
> L64: - Claude Code, on a Pro subscription or
> L86: Both sleeves — and the shared Monitor safety net — are just **Claude

## 星数曲线

```mermaid
xychart-beta
    title "RenwayAILab/automated-ai-trading-bot 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 7, 8, 11, 11]
```

2026-12-28 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b5b0874e2e06` · [字段定义](../../DATASET.md)*
