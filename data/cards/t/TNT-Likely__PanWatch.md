# TNT-Likely/PanWatch

⭐ 2,698 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/TNT-Likely/PanWatch) · [官网](https://github.com/TNT-Likely/PanWatch#quick-start) · 个人维护 · 中文 README

**自托管 A股/港股/美股的 AI 盯盘与持仓分析工具**

自托管的个人股票监控 Web 应用：管理多个券商账户的持仓与盈亏，用 TradingAgents 多智能体流程（四类分析师、多空辩论、风控、PM 决策）对持仓做深度分析，并支持盘前/盘中/收盘定时 Agent、条件组合价格提醒、机会评分列表与模拟交易。报告与提醒可推送至 Telegram、企业微信、钉钉、飞书、Bark 或 webhook。模型侧由用户自配 OpenAI 兼容服务或本地模型，Docker 部署，提供 PWA 与 iOS/Android 测试版客户端；ETF 深度分析不含基金持仓/费率等结构化数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- TradingAgents 九角色深度分析：多空辩论、风控与 PM 决策备忘录
- 盘前/盘中/收盘定时 Agent，自动过滤交易所休市日
- 价格提醒支持 AND/OR 条件组合、冷却与多通知渠道
- MCP 接入（23 读 + 10 可选写工具）与官方 Agent Skill

## 适用场景

- 自托管盯盘，定时收到盘前计划与收盘复盘报告
- 对持仓个股跑多智能体深度分析并查看推理链
- 组合多条件价格提醒并推送到企业微信/飞书等
- 把 Claude Code/Cursor 等客户端接入个人投资数据后端

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Monitor A-shares, Hong Kong, and U.S. stocks, manage your portfolios, and research ideas with TradingAgents. Self-h
> L62: |**AI research**|Follow technical, sentiment, news, and fundamentals analysis through debate, risk review, and a po
> L168: Select the brain icon beside a holding to start TradingAgents deep analysis. Four analyst roles feed a bull/bear d

## 星数曲线

```mermaid
xychart-beta
    title "TNT-Likely/PanWatch 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2516 --> 2709
    line [2532, 2536, 2555, 2556, 2558, 2564, 2568, 2573, 2576, 2592, 2599, 2605, 2608, 2614, 2619, 2636, 2650, 2661, 2670, 2679, 2681, 2684, 2685, 2687, 2693]
```

2026-11-19 2,532 → 2026-12-18 2,693（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `48715036db34` · [字段定义](../../DATASET.md)*
