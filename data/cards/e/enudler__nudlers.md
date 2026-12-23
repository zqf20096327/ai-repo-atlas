# enudler/nudlers

⭐ 32 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/enudler/nudlers) · [官网](https://nudlers.com/money/) · 个人维护

**面向以色列银行与信用卡的自托管个人理财追踪面板**

聚合以色列各家银行与信用卡的交易数据，提供统一仪表盘、预算管理、周期性扣款追踪与 30 天余额预测。分类采用规则匹配、历史学习与按需补充三阶段机制，本地计算异常洞察（涨价、新增订阅、消费激增）并经 WhatsApp 推送日报。凭据以 AES-256-GCM 加密存于内存锁定的 Vault，支持 passkey 解锁。通过 Docker 或 Node.js/PostgreSQL 自托管，支持希伯来语/英语 RTL 界面，并可经 MCP 协议接入外部 AI 助手查询财务数据。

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

- 聚合 13 家银行与 4 家信用卡机构交易数据
- 三阶段自动分类机制与本地异常洞察计算
- 内存锁定 Vault 加密凭据，支持 passkey/生物识别解锁
- MCP 协议接入 Claude/Cursor/Gemini 等 AI 助手

## 适用场景

- 把分散在多个银行 App 的以色列账户交易汇总到一个面板
- 自动发现订阅涨价和被遗忘的免费试用转扣费
- 让 AI 助手通过对话查询自己的消费记录

## 场景标签

 · 领域:个人理财工具

## 证据(README 行号)

> L3:  Your Personal Finance Command Center for Israeli Banking
> L73: Ask questions about your finances in plain language. Bring your own AI provider — any OpenAI-compatible API works (
> L204: - **Docker** (recommended) OR Node.js 22+ with PostgreSQL 16+

## 星数曲线

```mermaid
xychart-beta
    title "enudler/nudlers 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-23"]
    y-axis "stars" 30 --> 33
    line [31, 32, 31, 32, 32]
```

2026-11-24 31 → 2026-12-23 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6b4a48b5dfa6` · [字段定义](../../DATASET.md)*
