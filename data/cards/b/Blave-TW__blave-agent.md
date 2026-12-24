# Blave-TW/blave-agent

⭐ 412 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Blave-TW/blave-agent) · [官网](https://blave.org) · 组织维护 · 中文 README

**AI agent 量化交易桌面工作台：从策略回测到实盘下单**

面向交易者的桌面量化工作台（macOS/Windows 安装包，Electron 构建）：用户选择 Claude Code、Codex、DeepSeek key 或内置 AI 作为 agent，用自然语言描述策略思路，由 agent 生成策略并接入内置的回测、参数扫描、walk-forward 验证、前瞻检查与 MCPT p-value 检验流程；已接入 Binance、OKX、Bybit 等交易所及台湾期货商，支持模拟盘（免 key）与实盘下单，资金分配与恢复交易仅由用户操作。提供付费云端运行方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述策略，agent 生成后进入统一回测/验证流程
- 接入 Binance、OKX、Bybit 等 9 家加密交易所与台湾期货商
- 模拟盘交易无需 API key，实盘每笔订单与交易所核对并记录审计日志
- 多语言 README（英/繁中/简中/日/西/葡/越）

## 适用场景

- 把一个交易想法快速转成可回测的策略
- 管理多个策略的回测、参数扫描与版本
- 用模拟盘验证后再接入交易所实盘

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **Quant Infrastructure for AI Agents**
> L4: Use Claude Code, Codex or the built-in AI, with paper trading and live orders ready. Free and open source.
> L21: - **Auto-trading already wired up.** Binance, OKX, Bybit, BingX, Gate.io, Bitget, StockCoin, Bitunix, Hyperliquid (

## 星数曲线

```mermaid
xychart-beta
    title "Blave-TW/blave-agent 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 360 --> 416
    line [364, 369, 379, 382, 383, 389, 391, 394, 395, 397, 401, 402, 406, 408, 409, 412]
```

2026-11-25 364 → 2026-12-24 412（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `258cafac5953` · [字段定义](../../DATASET.md)*
