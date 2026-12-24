# iAmGiG/OptionsCommander

⭐ 24 · Python · AGPL-3.0 · 推送 2026-11-26 · [GitHub](https://github.com/iAmGiG/OptionsCommander) · [官网](https://github.com/iAmGiG/OptionsCommander/wiki) · 个人维护

**基于 Alpaca 模拟账户的多 agent 期权/交易研究与执行平台**

一个运行在 Alpaca paper account 上的规则化交易系统：交互式 CLI 按用户请求下单，cron 定时例程管理移动止损、警报与每日记录；默认 CONFIRM 模式需人工确认，拒绝做空。研究部分用 walk-forward、样本外检验、交易成本建模与多重检验校正评估 MACD+RSI、TSMOM、GEX 等策略，README 报告的多项结论是"无 edge"。LLM（gpt-4o-mini）仅用于把自由文本解析为类型化请求，agent 于 #331 退役。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLMParser 将自由文本解析为类型化交易请求，命令先行路由，仅一处调用模型
- 定时例程重置移动止损、记录账户/成交/警报并输出每日报告
- 研究方法：walk-forward、样本外、交易成本与 look-ahead 检查、多重检验校正
- 人工确认（CONFIRM）默认模式与人类监督定位

## 适用场景

- 在模拟账户上练习人工监督下的期权交易流程
- 以严格样本外方法回测并复核技术指标策略
- 搭建带定时止损与每日报告的个人交易记录系统

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L27: **OptionsCommander** is a research-driven trading platform on Alpaca Markets. It runs on a paper account: scheduled
> L87: - **One model call per request**: `LLMParser` (`src/parsers/llm_parser.py`) turns free text into a parsed request w

## 星数曲线

```mermaid
xychart-beta
    title "iAmGiG/OptionsCommander 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-16", "2026-12-24"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-25 23 → 2026-12-24 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `630f55f52e83` · [字段定义](../../DATASET.md)*
