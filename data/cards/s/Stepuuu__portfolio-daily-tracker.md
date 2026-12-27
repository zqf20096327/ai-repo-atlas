# Stepuuu/portfolio-daily-tracker

⭐ 48 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Stepuuu/portfolio-daily-tracker) · 个人维护 · 中文 README

**自托管个人投资记录复盘工具，支持 A股/港股/美股多币种**

自托管的投资交易日志应用：记录个人在 A股、港股、美股三市场的交易，从公开行情源折算各账户人民币价值，提供交易复盘（对比不操作的收益）、对指数（沪深300/恒指/标普500）的收益回撤、逐股交易标注、每日简报与规则回测。数据写入本地 SQLite 文件，无登录、不下单。可选接入聊天模型助手，助手只能提出建议预览，需用户确认。界面中英双语。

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

- 交易复盘：将实际买卖结果与持有不动对比
- 多账户、三市场、三币种（CNY/HKD/USD），折算人民币计价
- 同花顺/东方财富/通达信对账单文件导入预设，CSV/TXT/XLS 导入
- 可选 LLM 助手，仅生成需确认的提案预览

## 适用场景

- 记录并复盘自己在 A股/港股/美股的每笔交易
- 对比自己操作与持有不动的收益差异
- 用简单规则（均线/反弹/突破）做回测比较

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L159: ## The assistant proposes, you decide
> L164: - **It can only propose.** Entries, alerts, plans and the conclusions it would like to remember are previews that 
> L5: A self-hosted record and review of your own trades in mainland Chinese (A-share), Hong Kong and US stocks.

## 星数曲线

```mermaid
xychart-beta
    title "Stepuuu/portfolio-daily-tracker 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-28 48 → 2026-12-27 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ab4d5ddcf1ec` · [字段定义](../../DATASET.md)*
