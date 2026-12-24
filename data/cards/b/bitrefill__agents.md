# bitrefill/agents

⭐ 33 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/bitrefill/agents) · [官网](https://www.bitrefill.com) · 组织维护

**让 AI agent 浏览/购买礼品卡、充值与 eSIM 的技能包**

Bitrefill 官方的 Agent Skills 技能与插件包：为 AI 编码代理提供浏览、购买、管理礼品卡、手机充值与 eSIM 的工具，覆盖 180+ 国家，支持加密货币、Lightning、USDC(x402)、账户余额、Apple/Google Pay 等支付。以便携 plugin.json + mcp.json 形式分发，附带 Codex、Claude Code/Cowork、Cursor/Grok Bot 兼容清单，内置 eCommerce MCP 连接器，经 OAuth 连接 Bitrefill 账户；未登录时可经 npx CLI 游客结账。每笔订单默认需用户确认，未登录的聊天应用只查询不购买。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 符合 Agent Skills 规范的单技能包，内置 eCommerce MCP 连接器
- 支持 Codex、Claude Code/Cowork、Cursor/Grok Bot、Hermes、OpenClaw 等多宿主安装
- 支付路由：余额、加密货币、x402 钱包、游客结账（npx @bitrefill/cli）
- 订单需用户确认，聊天应用中仅搜索与报价

## 适用场景

- 在 Claude Code 里对话式购买礼品卡或手机充值
- 为 AI agent 接入 Bitrefill 的搜索、下单与订单查询工具
- 游客身份让 agent 生成支付链接购买数字商品

## 场景标签

 · 领域:AI agent 生态/电商集成

## 证据(README 行号)

> L3: A unified, capability-aware agent skill for Bitrefill — enabling AI agents to browse, buy, and manage gift cards, mo
> L11: |Plugin|Portable plugin.json + mcp.json; compatibility manifests for Codex, Claude Code / Cowork (`.claude-plugin/`
> L119: - **Connector:** `https://api.bitrefill.com/mcp` (HTTP, OAuth with your Bitrefill account, no API key): search, pr

## 星数曲线

```mermaid
xychart-beta
    title "bitrefill/agents 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-14", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-25 30 → 2026-12-24 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fdc268bee161` · [字段定义](../../DATASET.md)*
