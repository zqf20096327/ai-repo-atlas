# Blave-TW/blave-agent

⭐ 414 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Blave-TW/blave-agent) · [官网](https://blave.org) · 组织维护 · 中文 README

**让 Claude Code/Codex 代理完成策略回测与实盘的量化桌面工作台**

面向个人交易者的开源桌面工作区（macOS/Windows，Electron），将 Claude Code、Codex、DeepSeek key 或内置 AI 接入量化流程：代理读取网页构思策略，用统一校验流程（look-ahead 检查、MCPT p-value、参数平台与 walk-forward）做回测，并对接 12 家以上加密货币交易所与台湾期货商执行模拟盘和实盘下单。资金分配与恢复交易仅限用户操作，代理只能停止；每笔订单与交易所核对并记录审计日志。支持内置安装包下载或 Node.js 22.12+ 源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 Claude Code、Codex、DeepSeek key 或内置 AI 作为策略生成代理
- 统一策略校验：look-ahead 检查、MCPT p-value、参数平台、walk-forward
- 对接 Binance、OKX、Bybit 等 11 家加密交易所及群益、永丰等台湾期货商
- 模拟盘无需 API key，订单记录到 state/audit.jsonl 审计日志

## 适用场景

- 用自然语言把交易想法变成经过校验的回测策略
- 在模拟盘上先验证策略再接入交易所实盘
- 把加密货币与台湾期货策略集中在一个桌面应用里管理

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **Quant Infrastructure for AI Agents**
> L24: - **Pick your AI.** Claude Code, Codex, a DeepSeek key, or Blave AI.

## 星数曲线

```mermaid
xychart-beta
    title "Blave-TW/blave-agent 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 387 --> 416
    line [389, 391, 394, 395, 397, 401, 402, 406, 408, 409, 412, 413, 414, 414]
```

2026-12-03 389 → 2027-01-02 414（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5dcbbfea4683` · [字段定义](../../DATASET.md)*
