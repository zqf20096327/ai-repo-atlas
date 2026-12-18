# YZXBiz/copytrading

⭐ 104 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/YZXBiz/copytrading) · [官网](https://github.com/YZXBiz/copytrading/releases) · 个人维护 · 中文 README

**macOS 应用：将 Discord 交易信号按风控限制跟单到 Alpaca 账户**

本地运行的 macOS 桌面应用（Electron+React 前端加 Python 引擎），读取 Discord 频道中交易者发布的股票指令，由用户选择的模型解析为具体订单，逐笔检查每账户的日亏损、单笔、单标的与总敞口限制后下单到 Alpaca。每笔买入以 lot 关联原帖可单独卖出，支持多 guru 并行跟多账户、跟进止损单、guru 战绩对比、CLI 与 MCP server 无窗口配置。含不自主下单的助手。开发者预览，未通过实盘验证，建议先用纸面账户。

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

- 模型解析帖子时要求每个代码、价格、比例均出现在原帖文本中，不得编造数字
- 每账户独立风控限制，复制买入前逐单检查
- CLI/MCP server 支持脚本与 agent 读取、暂停应用，交易动作需应用内批准
- 密钥经 Keychain 加密存于本地，引擎与 broker 崩溃或休眠后对账

## 适用场景

- 用自己的限额跟随 Discord 交易者的股票指令
- 在多个 Alpaca 纸面/实盘账户并行跟多位交易者
- 用脚本或 coding agent 通过 CLI 配置与控制跟单进程

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: CopyTrading is a macOS app that reads the stock calls traders post on Discord, turns each one into an exact order, 
> L50: - **An assistant that cannot trade on its own.** ⌘J answers from your real posts and accounts. Anything that could 
> L99: A desktop app (Electron and React) supervises one local Python engine. The engine owns every decision, keeps it in 

## 星数曲线

```mermaid
xychart-beta
    title "YZXBiz/copytrading 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-03", "2026-12-18"]
    y-axis "stars" 102 --> 105
    line [104, 103, 104, 104]
```

2026-11-19 104 → 2026-12-18 104（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d8b96bea9303` · [字段定义](../../DATASET.md)*
