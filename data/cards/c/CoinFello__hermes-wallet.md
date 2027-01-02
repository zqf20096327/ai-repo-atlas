# CoinFello/hermes-wallet

⭐ 20 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/CoinFello/hermes-wallet) · [官网](https://coinfello.com) · 组织维护

**让 Hermes Agent 执行 DeFi 操作的钱包插件**

Hermes Agent 的 CoinFello 插件：通过 27 个 coinfello_* 工具让 agent 从用户自有钱包执行 swap、bridge、lend、LP、perp 交易与定时策略，连接 CoinFello 的 MCP 服务器读取余额、持仓、报价与收益。安全机制包括钱包侧强制执行的每日支出限额（调低即时生效、调高需浏览器确认）、每步操作的审批提示，以及经 Hermes OAuth 2.1 + PKCE 的登录授权，可随时从 CoinFello 撤销 agent 访问。安装走 Hermes 插件目录或源码脚本，需 Hermes 0.23.5+ 才能在聊天中显示卡片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个 agent 工具覆盖 swap/bridge/lend/LP/perp 与定时策略
- 钱包侧强制每日支出限额，调低即时生效、调高需浏览器审批
- Hermes OAuth 2.1 + PKCE 登录，插件不经手 token，支持随时撤销
- 支持 Ledger 硬件钱包与 WalletConnect 手机钱包连接

## 适用场景

- 用自然语言让 agent 代为执行链上交易与跨链
- 设置每日限额后让 agent 定时运行定投或策略
- 在一个对话界面查询多链余额、持仓与报价
- 通过 Ledger 硬件钱包让 agent 代为发起转账

## 场景标签

`金融量化` `工作流自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L58: The plugin talks to CoinFello's MCP server. Sign-in is Hermes's own OAuth:
> L69: **27 agent tools** (toolset `coinfello`):
> L130: hermes plugins install hermes-wallet

## 星数曲线

```mermaid
xychart-beta
    title "CoinFello/hermes-wallet 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 15 --> 21
    line [16, 18, 19, 20, 20]
```

2026-12-19 16 → 2027-01-02 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5ae461862cb5` · [字段定义](../../DATASET.md)*
