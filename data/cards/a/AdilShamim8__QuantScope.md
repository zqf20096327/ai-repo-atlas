# AdilShamim8/QuantScope

⭐ 10 · Python · MIT · 推送 2026-03-26 · [GitHub](https://github.com/AdilShamim8/QuantScope) · [官网](https://github.com/AdilShamim8/QuantScope) · 个人维护

**面向散户投资者的全球股票量化分析平台，LLM 仅负责解释**

覆盖 35+ 交易所的量化股票分析平台：基于确定性的技术指标公式（RSI/MACD/Bollinger/ATR/SMA）生成综合评分，计算 ATR 仓位规模、止损、夏普比率、最大回撤等风险参数；数据来自 Yahoo Finance 并经六项校验。LLM（6 家服务商自动回退）仅接收预计算数字生成通俗解释，无 API key 时用模板回退，系统可完全脱离 AI 运行。提供 Web 界面、REST API、CLI 与 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RSI/MACD/ATR 等确定性指标与 -4~+4 综合评分（声明非预测）
- ATR 仓位规模与止损的自动化风险管理
- LangChain 接入 6 家 LLM 服务商并自动回退，无 LLM 时模板生成解释
- 交易所感知的年化计算（252/245/244 交易日）

## 适用场景

- 比较苹果、丰田、三星等多交易所股票的量化指标
- 为投资组合计算仓位规模与止损点位
- 让 AI 把分析数字翻译成通俗解释
- 不配置任何 API key 离线跑纯量化分析

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **Math makes the decisions. AI explains them. System works without AI.**
> L74: 1. **No ML model.** Technical indicators are deterministic formulas.
> L78: 2. **LLM for explanation only.** LLM receives pre-computed numbers.

## 星数曲线

```mermaid
xychart-beta
    title "AdilShamim8/QuantScope 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c9892d883027` · [字段定义](../../DATASET.md)*
