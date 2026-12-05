# qrak/LLM_trader

⭐ 143 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/qrak/LLM_trader) · [官网](https://semanticsignal.qrak.org) · 个人维护

**实验性 LLM 交易 agent：模型分析行情并留下完整决策与亏损记录**

Python 编写的加密货币模拟盘交易 agent：每根 K 线收盘后将市场指标、新闻与已平仓交易记忆送入文本模型，产出交易决策，再用确定性风控规则校验模型回答；图表仅用于仪表盘与 Discord 展示而非模型输入。公开结果为模拟盘数据，项目自带 67 天窗口的统计账本与复现脚本，明示不构成盈利证据。要求 Python 3.13，经 git clone 源码安装运行，可选转发订单需独立执行器。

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

- 每周期将指标/新闻/交易记忆送入文本模型并做风控校验
- 公开模拟盘账本与 results_report.py 复现脚本
- 本地 OpenAI 或 Anthropic 兼容服务器可作模型后端
- 3,179 个测试，仪表盘运行于 localhost:8000

## 适用场景

- 在模拟盘环境观察 LLM 驱动的交易决策流程
- 复现并核查公开账本中的交易统计
- 接入本地兼容服务器运行交易分析

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: **Semantic Signal** is an experimental trading agent. On each closed candle it sends market indicators, news and cl
> L56: Python **3.13** only, ~3 GB of disk, one API key (or any local OpenAI- or Anthropic-compatible server). Platform la

## 星数曲线

```mermaid
xychart-beta
    title "qrak/LLM_trader 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-03", "2026-12-05"]
    y-axis "stars" 134 --> 144
    line [140, 135, 140, 141, 143, 143]
```

2026-11-02 140 → 2026-12-05 143（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `24aad4020bbe` · [字段定义](../../DATASET.md)*
