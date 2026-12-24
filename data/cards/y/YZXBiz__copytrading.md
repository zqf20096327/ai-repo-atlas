# YZXBiz/copytrading

⭐ 104 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/YZXBiz/copytrading) · [官网](https://github.com/YZXBiz/copytrading/releases) · 个人维护 · 中文 README

**macOS 跟单应用：将 Discord 交易信号按风控限制转入 Alpaca 账户**

本地优先的 macOS 应用：读取 Discord 上交易者发布的股票指令，由所选模型逐条解析为精确订单，在下单前逐项检查单笔/单标的/总敞口/日亏损限制，再通过 Alpaca 账户执行。每笔买入以 lot 记录对应原帖，支持按 lot 卖出、跟随帖中止损、多 guru 对比（胜率/已实现收益）与多个账户并行跟单。桌面端为 Electron+React，监督一个本地 Python 引擎（数据存 SQLite），另提供 CLI、MCP server 与 Docker 化的无界面引擎。开发者预览阶段，建议先用 Alpaca paper 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型解析帖文时要求每个代码/价格/份额都出现在原帖中，防止编造数字
- 下单前的多层限额检查与人工审批对话框
- 每笔持仓可溯源到原帖（lot 级卖出与同步）
- CLI/MCP server 供脚本或编码 agent 读取与暂停应用

## 适用场景

- 在 Alpaca paper 账户上跟随信任的 Discord 交易者并限制风险
- 同时跟多个 guru，各自进独立账户并比较表现
- 让编码 agent 通过 MCP 安全地查看与暂停跟单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: CopyTrading is a macOS app that reads the stock calls traders post on Discord, turns each one into an exact order, 
> L40: - **Posts become exact orders.** A model you choose reads each post, and every ticker, price, and fraction must app
> L50: - **An assistant that cannot trade on its own.** ⌘J answers from your real posts and accounts. Anything that could 

## 星数曲线

```mermaid
xychart-beta
    title "YZXBiz/copytrading 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-24"]
    y-axis "stars" 102 --> 105
    line [103, 104, 104]
```

2026-11-25 103 → 2026-12-24 104（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `20a532abc67a` · [字段定义](../../DATASET.md)*
