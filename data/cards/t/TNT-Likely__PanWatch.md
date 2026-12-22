# TNT-Likely/PanWatch

⭐ 2,711 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/TNT-Likely/PanWatch) · [官网](https://github.com/TNT-Likely/PanWatch#quick-start) · 个人维护 · 中文 README

**自托管的A股/港股/美股AI盯盘与持仓分析工具**

自托管的个人股票监控与投资工作台：管理多券商账户持仓与盈亏，通过 TradingAgents 九智能体流程（技术/情绪/新闻/基本面分析→多空辩论→风控→PM 决策备忘录）对持仓做深度分析，按盘前/盘中/收盘调度定时任务，支持 AND/OR 组合条件价格提醒、AI 评分机会列表、模拟交易，并通过 Telegram/企业微信/钉钉/飞书/Bark/webhook 推送。部署方式为 Docker 镜像，提供 PWA 与 iOS/Android 测试版客户端，内置 MCP 端点可接入 Claude Code、Cursor 等客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TradingAgents 深度分析：四个分析师角色加多空辩论、风控与 PM 决策
- 盘前/盘中/收盘定时 Agent，自动过滤交易所节假日
- MCP 服务端：23 读/10 写工具、PAT 鉴权与内置 Prompts
- PWA 可安装到手机主屏，iOS TestFlight 与 Android 封闭测试

## 适用场景

- 自托管监控A股/港股/美股持仓并接收实时提醒
- 对单只股票跑九智能体深度分析获取决策备忘录
- 模拟交易跟踪信号策略的净值表现
- 把持仓数据作为 MCP 后端接入 Claude Code/Cursor

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L1: PanWatch — Self-hosted AI stock monitoring
> L5:  Monitor A-shares, Hong Kong, and U.S. stocks, manage your portfolios, and research ideas with TradingAgents. Self-h
> L62: |**AI research**|Follow technical, sentiment, news, and fundamentals analysis through debate, risk review, and a po

## 星数曲线

```mermaid
xychart-beta
    title "TNT-Likely/PanWatch 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2543 --> 2726
    line [2558, 2564, 2568, 2573, 2576, 2592, 2599, 2605, 2608, 2614, 2619, 2636, 2650, 2661, 2670, 2679, 2681, 2684, 2685, 2687, 2693, 2698, 2704, 2707, 2711]
```

2026-11-23 2,558 → 2026-12-22 2,711（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `300c2f0c33de` · [字段定义](../../DATASET.md)*
