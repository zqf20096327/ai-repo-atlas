# Blave-TW/blave-agent

⭐ 406 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Blave-TW/blave-agent) · [官网](https://blave.org) · 组织维护 · 中文 README

**给量化交易者的 AI agent 桌面工作台：从想法到回测与实盘**

面向 macOS 与 Windows 的 Electron 桌面工作台，用户选择 Claude Code、Codex、DeepSeek key 或内置 AI，将交易想法转为策略并进行回测、参数扫描与实盘/模拟交易。内置前瞻检查、MCPT p 值、参数平台与 walk-forward 等统一校验流程；默认计入真实手续费并对手续费为 0 给出警告。对接 Binance、OKX、Bybit 等交易所及台湾指数期货券商，支持无需 key 的 paper trading；每笔订单与交易所核对并写入审计日志，资金分配与恢复交易仅由用户执行。Apache-2.0 许可，另提供付费云托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Claude Code、Codex、DeepSeek key 或内置 AI 生成并回测策略
- 统一校验流程：前瞻检查、MCPT p 值、参数平台、walk-forward
- 对接 Binance/OKX/Bybit 等交易所与台湾指数期货，支持 paper trading
- 订单与交易所核对并记录至 state/audit.jsonl，资金操作仅限用户

## 适用场景

- 把 BTC 突破策略描述给 AI，自动完成回测
- 对新策略统一做前瞻检查与 walk-forward 验证
- 接入交易所进行模拟盘或实盘自动交易
- 电脑关机时用付费云托管保持策略运行

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **Quant Infrastructure for AI Agents**
> L24: - **Pick your AI.** Claude Code, Codex, a DeepSeek key, or Blave AI.

## 星数曲线

```mermaid
xychart-beta
    title "Blave-TW/blave-agent 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 342 --> 411
    line [347, 352, 355, 358, 362, 364, 369, 379, 382, 383, 389, 391, 394, 395, 397, 401, 402, 406, 406]
```

2026-11-18 347 → 2026-12-17 406（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f3cc3bba698d` · [字段定义](../../DATASET.md)*
