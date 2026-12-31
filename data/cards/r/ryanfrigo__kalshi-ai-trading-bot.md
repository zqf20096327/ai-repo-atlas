# ryanfrigo/kalshi-ai-trading-bot

⭐ 691 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ryanfrigo/kalshi-ai-trading-bot) · 个人维护

**给预测市场交易者的 Kalshi 交易机器人与风控工具箱**

面向 Kalshi 预测市场的 Python 交易机器人与构建工具集：提供 REST/WebSocket 客户端、风险治理器（日亏/回撤上限、手动停机文件）、带守卫的下单接口、SQLite 纸面交易、Brier/校准等优势测量，以及 CLI 与 MCP 服务器（11 个工具）。内置策略含数学规则型与 LLM 方向型两种，README 明确 AI 为可选项，所有可下单命令默认 dry run，需传 --live 才实际执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 风险治理器：日亏 5%/回撤 15% 上限与手动停机文件
- MCP 服务器向 Claude 等 MCP 客户端暴露 11 个工具，交易类默认 dry run
- Edge 测量：Brier 分数、log loss、对盘口优势与校准
- 纸面交易：信号写入 SQLite 并对真实结果结算

## 适用场景

- 在 Kalshi 上以预设风控规则进行纸面或实盘交易
- 用历史结算记录测量自己策略的预测优势
- 通过 MCP 让 Claude 按流程执行扫描、研究与下单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: Build a Kalshi strategy in Python. Compare it with a baseline, inspect fills and fees, then paper trade it. AI is op
> L60: |Shipped bot|LLM directional, NO-side "safe compounder". Market making is disabled and places no quotes.|`kalshi_to
> L170: The MCP server exposes the same tools to Claude Desktop, Claude Code or any other MCP client. It runs on your mach

## 星数曲线

```mermaid
xychart-beta
    title "ryanfrigo/kalshi-ai-trading-bot 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 664 --> 693
    line [667, 666, 667, 668, 672, 673, 675, 677, 678, 682, 683, 684, 688, 689, 690, 691, 691]
```

2026-12-02 667 → 2026-12-31 691（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `53e28fed4026` · [字段定义](../../DATASET.md)*
