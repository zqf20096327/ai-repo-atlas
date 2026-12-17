# YZXBiz/copytrading

⭐ 104 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/YZXBiz/copytrading) · [官网](https://github.com/YZXBiz/copytrading/releases) · 个人维护 · 中文 README

**macOS 本地应用：把 Discord 交易信号按风控限额复制到 Alpaca 账户**

Electron+React 桌面应用监督一个本地 Python 引擎：读取 Discord 频道帖子，由用户选择的模型逐条解析出订单，在下单前核对每日亏损、单笔、单标的与总敞口限额，再通过 Alpaca 账户执行，全程数据存于本地 SQLite。支持多 guru 多账户并行复制、持仓批次溯源到原帖、需人工确认的信号暂存待批；另带可交易前审批的 AI 助手、CLI 与 MCP server。当前为 developer preview，未用于实盘验证，需 Apple silicon Mac。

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

- 模型读帖生成订单，每个价格与股数须出现在原帖中
- 下单前检查每账户的日亏损/单笔/单标的/总敞口限额
- 持仓批次（lot）溯源到触发帖子，可单独卖出
- CLI 与 MCP server 支持脚本或编码代理读取与暂停应用

## 适用场景

- 用 Alpaca paper 账户跟单自己关注的 Discord 交易者
- 设置风控限额后自动复制多个 guru 的帖子
- 通过命令行或编码代理管理正在运行的跟单应用

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: CopyTrading is a macOS app that reads the stock calls traders post on Discord, turns each one into an exact order, 
> L40: - **Posts become exact orders.** A model you choose reads each post, and every ticker, price, and fraction must app
> L50: - **An assistant that cannot trade on its own.** ⌘J answers from your real posts and accounts. Anything that could 

## 星数曲线

```mermaid
xychart-beta
    title "YZXBiz/copytrading 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-12-03", "2026-12-17"]
    y-axis "stars" 102 --> 105
    line [104, 103, 104, 104]
```

2026-11-18 104 → 2026-12-17 104（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c97d0ef08552` · [字段定义](../../DATASET.md)*
