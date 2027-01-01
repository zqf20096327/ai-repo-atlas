# swapperfinance/swapper-toolkit

⭐ 852 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/swapperfinance/swapper-toolkit) · [官网](https://swapper.finance) · 组织维护

**为 AI agent 提供充值入金技能的 DeFi 工具包**

面向 AI agent 与编程助手的技能包：包含两个技能——swapper-deposit 让 agent 生成 Swapper 充值链接（含目标网络、代币与钱包地址），由用户在浏览器中确认完成入金；swapper-deposit-sdk 指导 agent 在项目中安装 npm SDK 并编写展示充值组件的代码。无插件代码、无 MCP 服务器、无后台进程、无需 API key，不索取私钥。支持法币入金（Mastercard/Visa/Apple Pay/Google Pay，170+ 国家）与经 Chainlink CCIP 的跨链桥。交易与 swap/钱包管理技能标注为即将推出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个技能：生成充值链接 + 指导集成 deposit-sdk（无代码、无后台进程、无需 API key）
- 每笔交易需用户显式确认，不存储或访问私钥
- 支持 14+ 网络（Ethereum、Base、Solana、Bitcoin 等），Bitcoin/Tron 可作支付来源
- 支持 open skills 标准，兼容 Claude Code/Cursor/Windsurf/CrewAI/AutoGPT 等框架

## 适用场景

- agent 执行交易前钱包余额不足时自动发起充值
- 用户让 agent 帮忙把法币换成加密货币并存入 DeFi 钱包
- 开发者让编程 agent 在 Next.js 应用中加入充值按钮组件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: ## Now for your AI agent
> L7: Before an agent can trade, place a bet, or open a position, its account needs funds. This toolkit gives your agent a
> L9: Works with Claude Code, Cursor, Windsurf, OpenClaw, GitHub Copilot, CrewAI, AutoGPT, and any AI agent framework that

## 星数曲线

```mermaid
xychart-beta
    title "swapperfinance/swapper-toolkit 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-12", "2026-12-13", "2027-01-01"]
    y-axis "stars" 849 --> 854
    line [850, 852, 853, 852, 852]
```

2026-12-02 850 → 2027-01-01 852（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9ef7443c510a` · [字段定义](../../DATASET.md)*
