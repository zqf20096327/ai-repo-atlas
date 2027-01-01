# TNT-Likely/PanWatch

⭐ 2,754 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/TNT-Likely/PanWatch) · [官网](https://github.com/TNT-Likely/PanWatch#quick-start) · 个人维护 · 中文 README

**自托管 AI 盯盘应用：A股/港股/美股持仓分析与实时提醒**

以 Docker 自托管部署的股票监控平台，覆盖中国大陆、香港、美股三市场的持仓管理、报价与 K 线、多条件价格提醒与模拟交易；接入 TradingAgents 多 agent 流程，从持仓出发执行技术、情绪、新闻与基本面四类分析，经多空辩论、风险评审后输出投资经理决策备忘与推理轨迹。支持定时盘前/盘中/收盘 agent 任务，通过 Telegram、企业微信、钉钉、飞书、Bark 或 webhook 推送报告；提供 MCP 接入（24 读工具、10 可选写工具）供 Claude Code、Cursor 等客户端连接，并提供可安装的 PWA 与 iOS/Android 移动端。ETF 深度分析不含基金持仓、费率等结构化数据。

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

- TradingAgents 九 agent 深度分析：四分析师角色+多空辩论+风险评审+PM 决策备忘
- 价格提醒支持 AND/OR 组合条件、冷却、每日上限与多通知渠道
- MCP 接入（24 读/10 写工具、内置 Prompts、审计日志）与官方 Agent Skill
- 支持 OpenAI 兼容服务商或通过 Ollama 接本地模型

## 适用场景

- 统一管理多个券商账户的持仓与盈亏并设置价格提醒
- 定时生成盘前展望、盘中监控与收盘日报
- 对单只股票/ETF 做多 agent 深度研究并推送到消息应用
- 通过 MCP 让 Claude Code/Cursor 查询与操作自己的投资数据

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: PanWatch — Self-hosted AI stock monitoring
> L25: > 🧠 **Start from a portfolio holding → let a nine-agent TradingAgents research team analyze it → follow the bull/be
> L71: |**MCP & AI Agents**|Connect Claude Code, Cursor, OpenClaw, or Cherry Studio to `/mcp` with scoped PATs (`mcp:read`

## 星数曲线

```mermaid
xychart-beta
    title "TNT-Likely/PanWatch 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2594 --> 2768
    line [2608, 2614, 2619, 2636, 2650, 2661, 2670, 2679, 2681, 2684, 2685, 2687, 2693, 2698, 2704, 2707, 2711, 2718, 2720, 2732, 2737, 2739, 2741, 2746, 2753, 2754]
```

2026-12-03 2,608 → 2027-01-01 2,754（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `318cc03b8790` · [字段定义](../../DATASET.md)*
