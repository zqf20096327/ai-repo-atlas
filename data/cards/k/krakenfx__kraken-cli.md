# krakenfx/kraken-cli

⭐ 1,343 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/krakenfx/kraken-cli) · [官网](https://kraken.com/kraken-cli) · 组织维护

**在终端或 AI agent 中交易 Kraken 加密资产、股票代币与期货的 CLI**

Kraken 官方命令行工具，通过安装脚本分发，覆盖加密现货、xStocks 代币化股票、外汇、永续与定期期货、质押等资产类别，目录含 191 条命令、15 个命令组。内置 MCP 服务器（kraken-mcp），可将 155 条命令作为工具接入 Claude Code、Cursor、Codex、Windsurf、Gemini CLI 等 AI 客户端，并附带 59 个 SKILL.md 格式的 agent 技能。安全机制包括无需账户的行情与模拟盘、OAuth 只交易不可提现的密钥、--validate 干跑校验，以及 MCP 端对危险调用的审批门槛；注意 CLI 本身下单不经确认提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，155 条命令可作为 AI agent 工具调用
- 59 个 SKILL.md agent 技能（DCA、网格交易、强平防护等）
- 实时价格的现货与期货 paper trading，无需账户
- 三级安全设计：无凭据行情/--validate 干跑/MCP 危险调用审批

## 适用场景

- 在终端直接查询行情、下单和管理 Kraken 账户
- 让 Claude Code/Cursor 等 agent 代为执行行情分析与交易流程
- 用实时价格的模拟盘演练策略后再转实盘
- 通过 --validate 与 workspace 隔离控制实盘下单风险

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L11: Trade Kraken from your terminal or connect it to Grok Bot, Claude, Cursor, and
> L12: Codex. One install covers crypto, xStocks\*, forex, and futures with built-in
> L161: The published catalog contains 191 commands across 15 groups; 155 of them are

## 星数曲线

```mermaid
xychart-beta
    title "krakenfx/kraken-cli 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 788 --> 1393
    line [838, 846, 851, 860, 879, 923, 943, 962, 970, 983, 1005, 1026, 1062, 1077, 1091, 1092, 1110, 1134, 1155, 1175, 1197, 1202, 1212, 1271, 1312, 1343, 1343]
```

2026-12-04 838 → 2027-01-02 1,343（+505）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `bd819165472d` · [字段定义](../../DATASET.md)*
