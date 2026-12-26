# Blave-TW/blave-agent

⭐ 413 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Blave-TW/blave-agent) · [官网](https://blave.org) · 组织维护 · 中文 README

**给量化交易者的 AI agent 桌面工作台：从交易想法到回测并实盘**

开源桌面应用（macOS/Windows，Electron），将 Claude Code、Codex、DeepSeek key 或内置 AI 接入量化交易工作流：agent 把自然语言描述的交易想法转成策略，执行回测、参数扫描、walk-forward 验证与 MCPT p-value 检查，并可对接 Binance、OKX、Bybit 等交易所及台指期货下单，支持免 key 的模拟盘。资金分配与恢复交易仅由用户操作，agent 只能停止；每笔订单与交易所核对并记录审计日志。另提供付费云托管。Apache-2.0 许可，Windows 安装包尚未签名。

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

- 接入 Claude Code、Codex、DeepSeek key 或内置 AI 驱动策略生成
- 回测链路含 look-ahead 检查、MCPT p-value、参数平台与 walk-forward
- 对接 9 家加密货币交易所与台湾期货商，含模拟盘（无需 API key）
- 订单经交易所核对并写入 state/audit.jsonl 审计日志

## 适用场景

- 把一段自然语言交易想法转成可回测的策略
- 回测通过后在加密货币交易所跑自动化交易
- 用模拟盘在不配置 API key 的情况下验证策略
- 多策略集中管理：回测、交易、参数扫描与版本保存

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **Quant Infrastructure for AI Agents**
> L24: - **Pick your AI.** Claude Code, Codex, a DeepSeek key, or Blave AI.
> L40: macOS 13+ (universal build) or Windows 10/11 x64. The Windows installer is not code-signed yet: choose More info › 

## 星数曲线

```mermaid
xychart-beta
    title "Blave-TW/blave-agent 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 376 --> 416
    line [379, 382, 383, 389, 391, 394, 395, 397, 401, 402, 406, 408, 409, 412, 413, 413]
```

2026-11-27 379 → 2026-12-26 413（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e8398d61e2ea` · [字段定义](../../DATASET.md)*
