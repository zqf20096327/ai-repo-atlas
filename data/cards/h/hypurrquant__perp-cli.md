# hypurrquant/perp-cli

⭐ 46 · TypeScript · MIT · 推送 2026-11-15 · [GitHub](https://github.com/hypurrquant/perp-cli) · 组织维护

**面向交易者与 AI agent 的多 DEX 永续合约命令行工具**

一个命令行工具，覆盖 10 个永续合约交易场所（Hyperliquid、Pacifica、Lighter、Aster 等），支持行情查询、下单交易、资金费率套利、跨所组合视图、跨链桥、TWAP/网格/DCA 等机器人策略与回测。面向交易者，也可交给 AI agent 使用：提供 31 个 MCP 工具、JSON/NDJSON 结构化输出、非交互式 agent 技能包和签名防护程序。行情查询无需 API key，账户与交易需通过 setup 向导创建加密钱包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 10 个可交易场所及 3 个仅行情场所
- 31 个 MCP 工具服务 Claude Desktop、Cursor 等客户端
- 内置 agent 技能包（命令参考、运维手册、策略框架、shell 脚本）
- 资金费率套利一键双边开平仓，19 种策略算法与回测

## 适用场景

- 在终端统一管理多个 DEX 的永续合约仓位与资金
- 扫描并执行跨所资金费率套利
- 让 Claude Code / Cursor 等 agent CLI 代为执行交易操作
- 运行网格、DCA、TWAP 等量化机器人策略

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: One CLI for perpetual futures across many DEXs — trade, compare funding, move funds and run bots from the terminal, 
> L176: `perp-mcp` serves 31 tools to Claude Desktop, Cursor and other MCP clients. Market data needs no keys; for account

## 星数曲线

```mermaid
xychart-beta
    title "hypurrquant/perp-cli 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-14", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-06"]
    y-axis "stars" 39 --> 47
    line [40, 41, 42, 43, 44, 45, 46, 46]
```

2026-11-06 40 → 2026-12-06 46（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d38d6bdeacae` · [字段定义](../../DATASET.md)*
