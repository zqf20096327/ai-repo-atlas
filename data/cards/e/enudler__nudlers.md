# enudler/nudlers

⭐ 32 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/enudler/nudlers) · [官网](https://nudlers.com/money/) · 个人维护

**面向以色列银行账户的自托管个人理财聚合仪表盘**

聚合以色列各银行与信用卡交易，提供统一仪表盘、预算管理、余额预测与定期付款追踪。分类采用三阶段机制：正则规则、历史分类学习、按需数据补充。Insights 视图在本地计算异常（订阅涨价、新定期扣款、类别支出尖峰），并通过 WhatsApp 发送每日摘要。AI 部分为自然语言问答（任意 OpenAI 兼容 API）与通过 MCP 让 Claude/Cursor/Gemini 查询财务数据。凭据经 AES-256-GCM 加密并使用内存锁定的 vault；支持 Docker 与 Node.js 部署。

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

- 三阶段自动分类：规则匹配 + 历史学习 + 选择性补充
- 本地计算的 Insights 异常检测（μ+2σ 类别尖峰、订阅涨价）
- BYO AI provider：任意 OpenAI 兼容 API 接入问答
- MCP 集成使 Claude/Cursor/Gemini 可查询交易与记账

## 适用场景

- 把分散在多个以色列银行 App 的账单聚合到一个仪表盘
- 自动发现悄悄涨价的订阅和被遗忘的试用转扣款
- 用自然语言询问本月餐饮、生鲜支出等财务问题

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Automatically aggregate, categorize, and analyze your finances from all Israeli banks and credit cards in one beaut
> L71: ### 🤖 AI-Powered Insights
> L81: ### 🔌 MCP Integration for AI Assistants

## 星数曲线

```mermaid
xychart-beta
    title "enudler/nudlers 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-25"]
    y-axis "stars" 30 --> 33
    line [31, 32, 31, 32, 32]
```

2026-11-26 31 → 2026-12-25 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1c2973d3a678` · [字段定义](../../DATASET.md)*
