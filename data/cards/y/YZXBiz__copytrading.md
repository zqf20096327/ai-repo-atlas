# YZXBiz/copytrading

⭐ 103 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/YZXBiz/copytrading) · [官网](https://github.com/YZXBiz/copytrading/releases) · 组织维护 · 中文 README

**把 Discord 交易信号按风控限制复制到 Alpaca 账户的 macOS 应用**

本地优先的 macOS 应用：读取 Discord 中交易者发布的股票调用，由用户选择的模型将其解析为精确订单，在下单前检查每日亏损、单笔、单标的与总敞口限制，再提交到 Alpaca 账户。每次买入以 lot 形式追溯到原帖，可单独卖出。桌面端为 Electron+React，监督一个本地 Python 引擎，数据存 SQLite 并在崩溃或睡眠后与券商对账。AI 助手只能回答与提出提案，任何可能下单的操作都需在应用内批准。处于 developer preview，未验证实盘交易，建议先用 paper 账户。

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

- 模型读帖解析订单，数值必须出现在帖子原文中以防编造
- 下单前的多层风控检查：每日亏损/单笔/单标的/总敞口限制
- 多 guru 并行复制到各自账户，支持 paper 与 live 混合
- 提供 CLI 与 MCP server，可被脚本或 coding agent 读取与暂停

## 适用场景

- 用 paper 账户跟随 Discord 交易者的调用并控制风险
- 同时跟踪多个 guru 并对比其胜率与已实现利润
- 通过命令行或 agent 查看运行状态并暂停复制

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: CopyTrading is a macOS app that reads the stock calls traders post on Discord, turns each one into an exact order, 
> L40: - **Posts become exact orders.** A model you choose reads each post, and every ticker, price, and fraction must app
> L53: Works with a dozen hosted model services, local models through Ollama, or any OpenAI-compatible address.

## 星数曲线

```mermaid
xychart-beta
    title "YZXBiz/copytrading 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-28"]
    y-axis "stars" 57 --> 108
    line [69, 80, 88, 100, 104, 61, 104, 103, 103]
```

2026-10-26 69 → 2026-11-28 103（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `da49c40f957d` · [字段定义](../../DATASET.md)*
