# Stepuuu/portfolio-daily-tracker

⭐ 48 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/Stepuuu/portfolio-daily-tracker) · 个人维护 · 中文 README

**个人自托管投资组合账本：确认式记账、实时行情与 AI 助手研究**

面向同时操作多个券商账户的个人投资者，将持仓记录在仅经确认预览后才变更的本地账本中，用公共行情源（东方财富、腾讯、Yahoo 依次回退）估值并标注每个价格来源与时效。围绕账本提供价格提醒、交易计划、盘前盘后简报、券商交割单导入与多币种折算；AI 部分包括可读取数据但只能提出变更建议的助手、可复现的研究工作台与回测。通过 Docker 或源码在本地运行，无登录与多用户支持。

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

- 预览-确认式账本：任何变更需确认入账，支持冲销与余额对账
- 行情源级联回退（东方财富→腾讯→Yahoo），每个价格标注来源与延迟状态
- 券商交割单导入（CSV/TXT/XLS/XLSX，UTF-8/GBK），同花顺/东方财富/通达信预设
- AI 助手只读数据、只提建议，回测声明自身局限

## 适用场景

- 把 A股/港股/美股持仓统一折算成人民币记账查看
- 设置止损、目标价等提醒规则并在交易时段监控
- 导入券商交割单批量补录交易流水
- 对单只证券做回测并与持有/大盘对比

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: price alerts, trade plans, pre- and post-market briefs, an assistant that can
> L163: and AI 助手 (optional chat model and key). Every step can be skipped and reopened
> L29: - **a broker connection.** It never logs in to a broker and places no orders.

## 星数曲线

```mermaid
xychart-beta
    title "Stepuuu/portfolio-daily-tracker 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-26", "2026-12-12"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-11-13 47 → 2026-12-12 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `ccdca5ee10ae` · [字段定义](../../DATASET.md)*
