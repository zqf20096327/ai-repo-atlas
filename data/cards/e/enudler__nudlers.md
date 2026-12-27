# enudler/nudlers

⭐ 32 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/enudler/nudlers) · [官网](https://nudlers.com/money/) · 个人维护

**面向以色列银行与信用卡的自托管个人财务追踪仪表盘**

自托管的个人财务管理应用：通过爬虫从 13 家以色列银行与 4 家信用卡机构聚合交易，提供统一仪表盘、预算管理、余额预测、周期性扣款与分期跟踪。分类采用三阶段机制（规则匹配、历史学习、按需补充抓取），Insights 视图本地检测订阅涨价、新增周期扣款与类别消费异常。支持每日 WhatsApp 摘要、内存锁凭据保险库（AES-256-GCM、passkey 解锁）、希伯来语/英语 RTL 双语界面。Docker 部署或 Node.js 26+ 与 PostgreSQL 16+ 自行搭建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从以色列银行与信用卡自动同步聚合交易
- 三阶段自动分类（规则、历史学习、按需抓取）
- 本地异常检测：订阅涨价、新增周期扣款、消费突增
- AES-256-GCM 内存锁凭据保险库与 passkey/生物识别解锁

## 适用场景

- 把分散在多家以色列银行和信用卡的交易汇总到一个仪表盘
- 自动发现订阅悄悄涨价或被遗忘的试用期扣款
- 设置分类预算并跟踪每日剩余额度与月底预测
- 通过 WhatsApp 接收每日财务摘要

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Your Personal Finance Command Center for Israeli Banking
> L5:  Automatically aggregate, categorize, and analyze your finances from all Israeli banks and credit cards in one beaut
> L73: Ask questions about your finances in plain language. Bring your own AI provider — any OpenAI-compatible API works (

## 星数曲线

```mermaid
xychart-beta
    title "enudler/nudlers 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-27"]
    y-axis "stars" 30 --> 33
    line [31, 32, 31, 32, 32]
```

2026-11-28 31 → 2026-12-27 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `730ca4046218` · [字段定义](../../DATASET.md)*
