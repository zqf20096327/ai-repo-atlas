# Blave-TW/blave-agent

⭐ 391 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Blave-TW/blave-agent) · [官网](https://blave.org) · 组织维护 · 中文 README

**面向交易者的量化桌面工作区：用 Claude Code/Codex 把交易想法变成回测策略并实盘运行**

基于 Electron 的 macOS/Windows 桌面应用，将策略构建、回测、参数扫描与实盘交易集中在同一工作区，由 Claude Code、Codex、DeepSeek key 或 Blave AI 生成与执行策略。内置过拟合检测（MCPT p-value、参数平台、walk-forward）、默认计入手续费、模拟交易，并接入 Binance、OKX、Bybit 等交易所及台湾指数期货券商；资金分配与恢复交易仅限用户操作，订单经交易所校验并写入审计日志。提供付费云端运行方案与 Telegram 交互。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 策略回测、参数扫描、版本管理与实盘交易集中在一个应用
- 过拟合检测：MCPT p-value、参数平台、walk-forward
- 自动交易接入 Binance、OKX、Bybit、BingX、Gate.io、Bitget 等及台湾期货券商
- AI 可选 Claude Code、Codex、DeepSeek key 或 Blave AI；支持网页读取生成回测想法

## 适用场景

- 把一段交易想法描述成可回测的策略并检查过拟合
- 接入加密货币交易所或台湾期货做自动交易
- 先用模拟交易（无需 API key）验证策略
- 关闭电脑后在云端继续运行策略并通过 Telegram 交互

## 场景标签

`金融量化` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Turn Trading Ideas Into Quant Strategies with AI**
> L4: Build, backtest and trade strategies live with Claude Code or Codex. Free and open source.
> L18: - **All your strategies in one app.** Backtest, trades, parameter scan and saved versions for each.
> L24: - **Pick your AI.** Claude Code, Codex, a DeepSeek key, or Blave AI.

## 星数曲线

```mermaid
xychart-beta
    title "Blave-TW/blave-agent 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 167 --> 411
    line [244, 187, 328, 340, 342, 345, 346, 347, 352, 355, 358, 362, 364, 369, 379, 382, 383, 389, 391, 391]
```

2026-11-02 244 → 2026-12-05 391（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `03e7e6cc66ac` · [字段定义](../../DATASET.md)*
