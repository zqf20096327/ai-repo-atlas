# Blave-TW/blave-agent

⭐ 383 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Blave-TW/blave-agent) · [官网](https://blave.org) · 组织维护 · 中文 README

**让 Claude Code/Codex 把交易想法变成回测并实盘的量化桌面工作台**

基于 Electron 的 macOS/Windows 桌面量化工作台：用户用自然语言描述交易想法，由 Claude Code、Codex、DeepSeek key 或 Blave AI 生成策略代码，在应用内完成回测、参数扫描、过拟合检验（MCPT p-value、参数平台、walk-forward）并接入交易所实盘/模拟盘。默认按真实费率计算并告警零费率回测；资金分配与恢复交易仅由用户操作，agent 只能停止。提供安装包下载与源码构建两条路径，云托管为付费服务。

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

- 回测内置过拟合检验：MCPT p-value、参数平台、walk-forward
- 接入 Binance、OKX、Bybit、BingX、Bitget 等交易所及台湾股指期货（群益/永丰/統一）
- 支持模拟盘（paper trading），无需 API key
- 每笔订单与交易所核对并记录到 state/audit.jsonl

## 适用场景

- 把一段均线交叉策略想法直接变成可回测的代码并查看结果
- 用参数扫描和 walk-forward 检验策略是否过拟合
- 策略回测通过后接入交易所做模拟盘或实盘
- 电脑关机时用付费云托管让策略继续运行

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L4: Build, backtest and trade strategies live with Claude Code or Codex. Free and open source.
> L24: - **Pick your AI.** Claude Code, Codex, a DeepSeek key, or Blave AI.

## 星数曲线

```mermaid
xychart-beta
    title "Blave-TW/blave-agent 星数(近 20 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 168 --> 402
    line [238, 243, 244, 187, 328, 340, 342, 345, 346, 347, 352, 355, 358, 362, 364, 369, 379, 382, 383, 383]
```

2026-10-28 238 → 2026-11-30 383（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5a8b87ad81d8` · [字段定义](../../DATASET.md)*
