# Stepuuu/portfolio-daily-tracker

⭐ 48 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Stepuuu/portfolio-daily-tracker) · 个人维护 · 中文 README

**自托管投资交易记录与复盘工具，覆盖 A股/港股/美股**

自托管的个人交易记录与复盘应用，覆盖 A 股、港股、美股三市场、三币种，从公开行情计算持仓估值与人民币市值。核心功能：交易复盘（对比持仓不动的结果）、收益与回撤（对照沪深 300/恒指/标普 500）、简单规则回测、每日早晚简报。支持手输或从券商文件导入（同花顺/东方财富/通达信预设）。不连接券商、不下单、不提供投资建议。可接 DeepSeek/OpenAI/Anthropic 等 LLM，助手仅能提出建议需人工确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交易复盘：对比自己交易与不操作的收益差异
- 每个价格标注来源与时间，不可信价格标记为估算
- 支持均线/反弹/突破三种规则回测，含 A 股交易规则
- 支持 DeepSeek/OpenAI/Anthropic 及 OpenAI 兼容端点

## 适用场景

- 记录并复盘 A股/港股/美股多账户交易
- 对比自己操作与单纯持有指数的收益差异
- 从券商对账单导入交易记录生成统一账本
- 用简单规则回测验证自己的交易纪律

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: A self-hosted record and review of your own trades in mainland Chinese (A-share), Hong Kong and US stocks.
> L161: Everything above works without it. If you want one, connect DeepSeek, OpenAI, Anthropic or any OpenAI-compatible e
> L123: - **Connect to a broker.** It never asks for a broker password and cannot place an order.

## 星数曲线

```mermaid
xychart-beta
    title "Stepuuu/portfolio-daily-tracker 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-27 48 → 2026-12-26 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c5c765016964` · [字段定义](../../DATASET.md)*
