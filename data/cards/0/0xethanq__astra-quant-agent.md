# 0xethanq/astra-quant-agent

⭐ 434 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**自托管的 OKX V5 永续合约 AI 量化决策与执行终端**

面向 OKX USDT 本位永续合约的自托管算法交易系统：公开工作台提供权益/保证金遥测、K 线与 SL/TP 覆盖层、AI 决策时间线与思维链审计、净 PnL 台账；管理端提供只读诊断的 AI 助手、62 条 fail-closed 风控门、多 playbook 策略路由、V3 策略工作台（含 Deflated Sharpe/CSCV PBO 反过拟合评估、Shadow Runner、回放审计）及 Key-Value Diff 提案与一键回滚。LLM 推理为可选，需 OpenAI 兼容 API key；未配置 OKX 三元组时执行保持 fail-closed。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 62 条 fail-closed 风险门与保守/平衡/激进风险预设
- AI 助手以只读工具诊断仓位、漏斗流失、决策轨迹，配置变更以 Diff 提案+预应用快照+一键回滚交付
- 策略工作台含反过拟合评估（Deflated Sharpe、CSCV PBO、块自助法）、Shadow Runner 与实盘-回放一致性审计
- 可选多席位模型委员会（Macro/Tech/Risk/CIO）与主模型自动回退

## 适用场景

- 自托管部署一套 OKX 永续合约的量化决策与执行终端
- 在实盘前用回测工作台做反过拟合策略评估与影子运行
- 通过 AI 助手只读审计仓位、风控冲突与决策链路

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L37:  - **Strategy Workbench**: New drafts default to `candidate_portfolio_v3`. Upgraded instances retain the `llm_portf

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 422 --> 436
    line [423, 424, 425, 426, 427, 429, 430, 431, 432, 433, 432, 433, 434, 435, 434, 434]
```

2026-11-20 423 → 2026-12-19 434（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `117f214b8bfc` · [字段定义](../../DATASET.md)*
