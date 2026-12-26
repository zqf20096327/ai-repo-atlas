# iiiichigo0/awesome-grok-trading

⭐ 3 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/iiiichigo0/awesome-grok-trading) · 个人维护

**给交易者/量化开发者的开源 Grok 自动交易机器人与回测工具集**

基于 xAI Grok 模型的开源量化交易项目：提供 6 个交易机器人（4-agent 委员会、突发新闻狙击、资金费率情绪、Polymarket 套利扫描等）、24 份策略文档和 8 个强制 lag=1 的回测脚本。核心机制包括实时信号输入（资金费率、持仓量、X watchlists）、Grok 4.20 四代理内部辩论，以及 LLM 无法覆盖的 19 条确定性 Python 风控规则。零依赖 Python 核心，支持 --demo/--dry-run 离线运行，实盘接入需 XAI_API_KEY。README 声明非财务建议、与 xAI/X Corp 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个交易机器人，均支持 --demo、--dry-run、--json 输出
- 19 条确定性 Python 风控规则与回撤 kill-switch，模型不可覆盖
- 8 个强制 lag=1、扣除费率与滑点的回测脚本
- 24 份策略文档与 50 条 Grok 提示词库

## 适用场景

- 用 4-agent 委员会对 BTC/ETH 等标的生成交易提案
- 对自己交易所的历史 OHLCV CSV 跑 lag=1 回测
- Polymarket 赔率与新闻贝叶斯套利扫描
- 搭建纸面交易台账验证策略后再考虑实盘

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5:  Autonomous trading bots, real-time X firehose alpha engines, and a 4-agent quant desk powered by Grok 4.7 &amp; Gro
> L85: 3. **19 Hard Deterministic Risk Rules (`core/risk_engine.py`):** Pure Python prop-desk guardrail. **Grok cannot ove
> L94: |**1**|**4-Agent Committee Desk**|`grok-4.20-multi-agent`|`x_search` + `web_search` + `code_execution` internal 4-a

## 星数曲线

```mermaid
xychart-beta
    title "iiiichigo0/awesome-grok-trading 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `cebed35cccfe` · [字段定义](../../DATASET.md)*
