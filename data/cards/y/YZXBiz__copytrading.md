# YZXBiz/copytrading

⭐ 104 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/YZXBiz/copytrading) · [官网](https://github.com/YZXBiz/copytrading/releases) · 个人维护 · 中文 README

**macOS 跟单应用：把 Discord 交易信号转成 Alpaca 订单**

本地优先的 macOS 应用，读取 Discord 上交易者的股票喊单，由所选模型解析为具体订单（价格与份额须出自原帖），按每账户的日亏损/单笔/单标的/总敞口限制检查后通过 Alpaca 下单；支持多 guru 多账户并行、按 lot 溯源到原帖、跟随止损、待确认喊单队列、guru 业绩对比与 K 线页面。桌面端为 Electron+React，监督一个本地 Python 引擎，数据存 SQLite，崩溃或睡眠后与券商对账。提供 CLI/MCP server 与无 GUI 引擎（含 Docker 镜像）。当前为 developer preview，未通过实盘验证，官方建议先使用 Alpaca paper 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型解析喊单时强制数字出自原帖，防止编造价格
- 下单前逐项检查每账户的风险限额，可多账户并行跟单
- 每个买入仓位以 lot 关联原帖，可单独卖出
- CLI 与 MCP server 可读取、暂停应用，交易动作须经应用内批准

## 适用场景

- 在自设限额内用 Alpaca paper 账户试验跟单 Discord 交易者
- 对比多个 guru 的胜率与已实现收益再决定跟随
- 通过手机端远程查看余额并确认待执行的喊单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: CopyTrading is a macOS app that reads the stock calls traders post on Discord, turns each one into an exact order, 
> L44: - **Posts become exact orders.** A model you choose reads each post, and every ticker, price, and fraction must app
> L54: - **An assistant that cannot trade on its own.** ⌘J answers from your real posts and accounts. Anything that could 

## 星数曲线

```mermaid
xychart-beta
    title "YZXBiz/copytrading 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 102 --> 105
    line [103, 104, 104]
```

2026-11-27 103 → 2026-12-26 104（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c4018c1116e3` · [字段定义](../../DATASET.md)*
