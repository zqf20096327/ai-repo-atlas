# Blave-TW/blave-agent

⭐ 414 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Blave-TW/blave-agent) · [官网](https://blave.org) · 组织维护 · 中文 README

**让 AI agent 把交易想法变成回测与实盘策略的桌面量化工作台**

面向 macOS 与 Windows 的开源 Electron 桌面应用：用户选择 Claude Code、Codex、DeepSeek key 或内置 AI，用自然语言描述策略想法，由 agent 生成可在应用内回测的策略。提供回测、参数扫描、look-ahead 检查、MCPT p 值、walk-forward 验证，默认计入手续费；接入 Binance、OKX、Bybit 等十余家交易所与台湾期货商的自动下单，并支持无需 key 的模拟盘。资金分配与恢复交易仅由用户操作，agent 只能停止。Windows 安装包尚未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述策略，agent 生成并回测（SMA 交叉等示例）
- look-ahead 检查、MCPT p 值、参数平台与 walk-forward 验证
- 接入 Binance/OKX/Bybit 等 10+ 交易所与台湾期货商实盘下单，支持 paper trading
- 订单与交易所核对并记录到 state/audit.jsonl

## 适用场景

- 把一段 BTC 突破策略想法交给 AI 生成并回测
- 对策略做参数扫描与 walk-forward 验证后接交易所实盘
- 用模拟盘在无需 API key 的情况下测试策略
- 下班关机后在云端继续运行策略并经 Telegram 对话

## 场景标签

`编码 Agent` `金融量化` · 领域:编码与开发

## 证据(README 行号)

> L4: Use Claude Code, Codex or the built-in AI, with paper trading and live orders ready. Free and open source.
> L21: - **Auto-trading already wired up.** Binance, OKX, Bybit, BingX, Gate.io, Bitget, StockCoin, Bitunix, CoinW, Hyperl
> L34: 3. Describe an idea:

## 星数曲线

```mermaid
xychart-beta
    title "Blave-TW/blave-agent 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 380 --> 417
    line [383, 389, 391, 394, 395, 397, 401, 402, 406, 408, 409, 412, 413, 414, 414]
```

2026-12-01 383 → 2026-12-31 414（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e1237683f850` · [字段定义](../../DATASET.md)*
