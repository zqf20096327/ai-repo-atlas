# ulsreall/web3-agent-kit

⭐ 24 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ulsreall/web3-agent-kit) · [官网](https://web3agentkit.tech/) · 组织维护

**为开发者提供构建与区块链交互的 AI agent 的 Python 工具包**

Python 工具包（PyPI 包名 web3-agent-kit，Python 3.10+，MIT 许可），用于构建与 9 条 EVM/Solana 链交互的 AI agent：自然语言目标解析、钱包管理、交易签名前的 SpendGovernor 限额与预签名授权门、DeFi 协议工具（Uniswap V2/V3、Aave V3、Curve、跨链桥）、代币安全检测、DCA 机器人、空投自动化、再质押、预言机聚合与 REST API。附 `wak` CLI（7 条命令）与 21 个示例脚本。README 标注为 beta 软件，写路径成熟度因模块而异，写交易需自行实现 AuthorizationProvider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 9 条链（Ethereum、Base、Arbitrum、Optimism、Polygon、Avalanche、BSC、Robinhood Chain、Solana）多链支持
- 6 个 LLM 提供方级联（OpenAI、Anthropic、Groq、DeepSeek、OpenRouter、Kimi）与自动回退
- SpendGovernor 限额与 fail-closed 预签名授权门，无绑定门的钱包拒绝签名写调用
- wak CLI 与 21 个示例脚本（DCA、sniper、空投、组合追踪等）

## 适用场景

- 用自然语言指令查询余额、执行代币兑换与跨链桥接
- 部署带限额与预签名授权的链上交易 agent
- 监控新流动性池并做蜜罐/税率/流动性安全检测
- 跨 EigenLayer、Babylon、Solana 协议做再质押与收益优化

## 场景标签

`Agent 框架` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **Build autonomous AI agents that interact with blockchains — in minutes, not months.**
> L52: Building AI agents that interact with blockchains is **hard**. You need to juggle RPC providers, wallet management,
> L182: - 🧠 **LLM-powered reasoning** — Multi-provider cascade (OpenAI, Anthropic, Groq, DeepSeek, OpenRouter, Kimi)

## 星数曲线

```mermaid
xychart-beta
    title "ulsreall/web3-agent-kit 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-19", "2026-12-23"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-24 22 → 2026-12-23 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `47043c7a31f3` · [字段定义](../../DATASET.md)*
