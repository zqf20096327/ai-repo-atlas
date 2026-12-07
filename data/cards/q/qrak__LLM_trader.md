# qrak/LLM_trader

⭐ 143 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/qrak/LLM_trader) · [官网](https://semanticsignal.qrak.org) · 个人维护

**LLM 交易代理：模拟盘交易且公开全部决策依据**

面向加密货币市场的实验性交易代理：每根 K 线收盘后，将市场指标、新闻与已平仓交易的记忆发送给文本模型，产出交易决策，并用确定性风险规则校验模型输出。图表仅用于仪表盘和 Discord 展示，不作为模型输入；默认模拟盘（paper trading），下单转发需要独立执行器。公开发布 67 天 BTC/USDC 窗口的完整账本与回放基准脚本，明示结果不代表盈利优势。仅支持 Python 3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- K 线收盘触发：指标+新闻+平仓记忆送入文本模型，风险规则校验后决策
- 公开交易账本与可复现报告脚本（results_report.py）
- 回放基准脚本将模型退出策略与 5 种机械规则对比
- 支持本地 OpenAI-/Anthropic- 兼容服务端作为 provider

## 适用场景

- 在模拟盘上观察 LLM 驱动交易策略的完整决策链
- 复现并核对已发布的交易统计与推理成本
- 将模型退出策略与机械出场规则做回放对比

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: **Semantic Signal** is an experimental trading agent. On each closed candle it sends market indicators, news and cl
> L73: Python **3.13** only, ~3 GB of disk, one API key (or any local OpenAI- or Anthropic-compatible server). Platform la

## 星数曲线

```mermaid
xychart-beta
    title "qrak/LLM_trader 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-12-03", "2026-12-07"]
    y-axis "stars" 134 --> 144
    line [135, 140, 141, 143, 143]
```

2026-11-07 135 → 2026-12-07 143（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `abbe69e31574` · [字段定义](../../DATASET.md)*
