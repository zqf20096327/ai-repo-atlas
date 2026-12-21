# bnlbnf/ai-cardnav

⭐ 10 · Python · MIT · 推送 2026-08-10 · [GitHub](https://github.com/bnlbnf/ai-cardnav) · [官网](http://relaywatch.online) · 个人维护 · 中文 README

**AI 订阅与卡网渠道的公开价格比价导航平台**

开源的 AI 订阅价格聚合与卡网渠道比价平台：周期采集 1,600+ 店铺、38,000+ 商品的公开报价，覆盖 ChatGPT、Claude、Gemini、Grok、Cursor 等产品的代充、账号、充值、API 额度等形态，支持按价格、库存、店铺、采集时间检索与排序。仅聚合展示，不参与交易；默认每 30 分钟刷新，失败保留旧快照并区分新鲜/保留数据。技术栈为 FastAPI + React + PostgreSQL（可选本地 JSON/CSV）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,600+ 店铺、38,000+ 商品的周期采集与跨店比价
- 每 30 分钟定时刷新，失败保留旧快照并区分 fresh/preserved 行
- 本地 JSON/CSV 与 PostgreSQL 分代导入双存储模式
- 附模型价格比较、官方 API 状态、AI 资讯等接口

## 适用场景

- 购买前比较不同卡网渠道的 AI 账号与 API 额度报价
- 查询某店铺商品库存与数据采集时间
- 商家通过 Issue 提交渠道收录以获得检索曝光

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3:  AI 订阅价格聚合与卡网渠道比价平台
> L22: AI CardNav 是一个开源的 AI 订阅价格聚合与卡网渠道比价平台，专注于整理和比较不同店铺、不同商品形态及不同购买渠道的公开价格。
> L26: AI CardNav 仅提供公开价格信息的整理、聚合与比价展示，不销售任何商品，也不参与用户与第三方渠道之间的交易。

## 星数曲线

```mermaid
xychart-beta
    title "bnlbnf/ai-cardnav 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b937ef6d8044` · [字段定义](../../DATASET.md)*
