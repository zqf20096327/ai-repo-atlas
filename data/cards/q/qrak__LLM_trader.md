# qrak/LLM_trader

⭐ 141 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/qrak/LLM_trader) · [官网](https://semanticsignal.qrak.org) · 个人维护

**面向交易者的 LLM 模拟盘交易代理，公开每笔决策与亏损**

Semantic Signal 是一个实验性交易代理：每根 K 线收盘后将市场指标、新闻与已平仓交易记忆发送给文本模型，模型输出再经确定性风控规则校验；图表仅用于仪表盘与 Discord 展示，不作为模型输入。默认模拟盘（paper trading），账本公开可查，可选订单转发需独立执行器。README 要求 Python 3.13、约 3GB 磁盘与一个 API key（或本地兼容服务器），附带可复现的结果报告脚本与 3,094 个测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个决策周期展示图表、提示词、检索的记忆与亏损记录
- 模型输出经确定性风控规则校验，非直接执行
- 公开账本与冻结快照，提供复现命令
- 支持 OpenAI 或 Anthropic 兼容的本地服务器接入

## 适用场景

- 在模拟盘环境观察 LLM 驱动交易策略的完整决策链
- 复现并核对公开账本中的交易统计
- 接入本地模型服务器运行交易分析循环

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: **Semantic Signal** is an experimental trading agent. On each closed candle it sends market indicators, news and cl
> L56: Python **3.13** only, ~3 GB of disk, one API key (or any local OpenAI- or Anthropic-compatible server). Platform la

## 星数曲线

```mermaid
xychart-beta
    title "qrak/LLM_trader 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-01"]
    y-axis "stars" 134 --> 142
    line [138, 139, 140, 135, 140, 141, 141]
```

2026-10-29 138 → 2026-12-01 141（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2c7b5c801c2b` · [字段定义](../../DATASET.md)*
