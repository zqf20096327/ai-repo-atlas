# dexoryn-china/polymarket-arbitrage-bot

⭐ 41 · Python · 推送 2026-11-19 · [GitHub](https://github.com/dexoryn-china/polymarket-arbitrage-bot) · 组织维护 · 中文 README

**面向 Polymarket 预测市场的自主 AI 交易代理**

针对 Polymarket 预测市场的 Python 交易代理，运行发现→研究→预测→风控→执行的完整闭环：通过 Gamma API 扫描市场，用 SerpAPI/Bing/Tavily 搜索并提取网页证据，GPT-4o/Claude/Gemini 三模型加权估算概率并按 Brier 分数自适应重训。风控含 15+ 项交易前检查与四级回撤热度；默认模拟交易，实盘需订单标志、配置、环境变量三道门同时解锁。提供 Flask 仪表盘（端口 2345）、SQLite 存储、SHA-256 审计链与 Telegram/Discord/Slack 告警。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三模型 LLM 集成预测，按类别自适应权重
- 15+ 项交易前风控检查与四级回撤热度
- 默认模拟交易，实盘需三重解锁门
- 9 标签页 Flask 仪表盘与 SHA-256 审计链

## 适用场景

- 在 Polymarket 上以模拟盘验证 AI 预测交易策略
- 自动扫描并筛选预测市场中可研究的机会
- 通过仪表盘监督交易代理的持仓与回撤

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: 面向 Polymarket 预测市场的自主交易代理。自动发现市场、搜集证据、通过多模型 AI 集成预测概率，并在严格风控下执行交易。
> L19: - **独立预测** — 三模型 LLM 集成（GPT-4o、Claude、Gemini）估算概率，不锚定当前市场价格

## 星数曲线

```mermaid
xychart-beta
    title "dexoryn-china/polymarket-arbitrage-bot 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-16", "2026-12-07"]
    y-axis "stars" 40 --> 43
    line [42, 41, 41]
```

2026-11-07 42 → 2026-12-07 41（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `18dda2d0d01e` · [字段定义](../../DATASET.md)*
