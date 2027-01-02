# bitrefill/agents

⭐ 34 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/bitrefill/agents) · [官网](https://www.bitrefill.com) · 组织维护

**让 AI agent 检索并购买 Bitrefill 礼品卡/充值/eSIM 的技能插件**

Bitrefill 官方发布的 Agent Skills 规范兼容插件：为 AI agent 提供浏览、购买、管理礼品卡、话费充值与 eSIM 的能力，覆盖 180+ 国家，支付支持加密货币、Lightning、USDC (x402)、账户余额、卡及 Apple Pay/Google Pay。通过打包的 eCommerce MCP 连接器（OAuth）与各宿主集成，提供 Codex、Claude Code/Cowork、Cursor/Grok Bot、Hermes、OpenClaw 等兼容清单；无账户时可通过 npm CLI 游客结账。每笔购买默认需确认，无人值守运行不购买。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 符合 Agent Skills 规范的统一技能，捆绑 eCommerce MCP 连接器
- 支持多宿主：Codex、Claude Code/Cowork、Cursor/Grok Bot、Hermes、OpenClaw、skills CLI
- 支付路由：加密钱包、x402、余额、卡与 Apple Pay/Google Pay
- 购买前报价并等待确认；无人值守运行不执行购买

## 适用场景

- 通过 AI agent 购买礼品卡或话费充值
- 为支持 MCP 的 agent 接入 Bitrefill 商务 API
- 在 Hermes/OpenClaw 等宿主中配置支付工具

## 场景标签

 · 领域:AI agent 技能/电子商务

## 证据(README 行号)

> L3: A unified, capability-aware agent skill for Bitrefill — enabling AI agents to browse, buy, and manage gift cards, mo
> L11: |Plugin|Portable plugin.json + mcp.json; compatibility manifests for Codex, Claude Code / Cowork (`.claude-plugin/`

## 星数曲线

```mermaid
xychart-beta
    title "bitrefill/agents 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-21", "2026-12-23", "2027-01-02"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-12-04 30 → 2027-01-02 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cbc119b4c0ef` · [字段定义](../../DATASET.md)*
