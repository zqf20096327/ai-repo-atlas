# TNT-Likely/PanWatch

⭐ 2,737 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/TNT-Likely/PanWatch) · [官网](https://github.com/TNT-Likely/PanWatch#quick-start) · 个人维护 · 中文 README

**自托管 AI 股票盯盘与持仓分析工具，覆盖A股/港股/美股**

自托管的股票监控 Web 应用：管理多个券商账户持仓与盈亏、AI 评分的机会列表、组合条件价格提醒、模拟交易、定时 agent（盘前/盘中/收盘工作流），以及基于 TradingAgents 的九 agent 深度分析（分析师角色→多空辩论→风控→基金经理决策备忘录）。通过 OpenAI 兼容接口或 Ollama 接入模型，通知支持 Telegram/企业微信/钉钉/飞书/Bark/Webhook，提供 /mcp 端点供 Claude Code、Cursor 等 MCP 客户端接入。以 Docker 镜像分发，镜像默认时区 Asia/Shanghai，需显式设置 TZ。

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

- TradingAgents 九 agent 深度分析：多空辩论、风控审查、基金经理决策与推理轨迹
- 定时 agent：盘前展望、盘中监控、每日报告，自动过滤交易所节假日
- MCP 接入：24 个读取工具、10 个可选写入工具、4 个内置 Prompt，配 PAT 鉴权
- 价格提醒支持 AND/OR 组合条件、冷却、每日上限与多通知渠道

## 适用场景

- 自托管监控我持有的 A股/港股/美股仓位并获得 AI 分析报告
- 用 Telegram 或钉钉/飞书接收盘中价格提醒与每日复盘
- 把持仓数据作为 MCP 后端接给 Claude Code 或 Cursor 查询
- 用模拟交易跟踪信号策略的资金曲线

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: PanWatch — Self-hosted AI stock monitoring
> L5:  Monitor A-shares, Hong Kong, and U.S. stocks, manage your portfolios, and research ideas with TradingAgents. Self-h
> L62: |**AI research**|Follow technical, sentiment, news, and fundamentals analysis through debate, risk review, and a po

## 星数曲线

```mermaid
xychart-beta
    title "TNT-Likely/PanWatch 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2557 --> 2753
    line [2573, 2576, 2592, 2599, 2605, 2608, 2614, 2619, 2636, 2650, 2661, 2670, 2679, 2681, 2684, 2685, 2687, 2693, 2698, 2704, 2707, 2711, 2718, 2720, 2732, 2737]
```

2026-11-27 2,573 → 2026-12-26 2,737（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `4bf13d856858` · [字段定义](../../DATASET.md)*
