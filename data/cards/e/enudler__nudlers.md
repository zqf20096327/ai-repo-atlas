# enudler/nudlers

⭐ 32 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/enudler/nudlers) · [官网](https://nudlers.com/money/) · 个人维护

**面向以色列银行和信用卡的自托管个人理财追踪仪表盘**

通过抓取聚合以色列 13 家银行与 4 家信用卡机构的交易，在统一仪表盘中进行分类、预算管理与余额预测。分类采用规则匹配、历史学习、按需补全三阶段机制；Insights 视图本地计算订阅涨价、新增周期扣款与消费异常。凭据以 AES-256-GCM 加密并存放于内存锁定保险库，支持 passkey 解锁；每日摘要通过 WhatsApp 直连推送。支持 Docker 部署，提供希伯来语/英语双语 RTL 界面。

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

- 聚合 13 家银行与 4 家信用卡机构的交易并自动同步
- 三阶段自动分类（规则、历史学习、选择性补全）
- 内存锁定凭据保险库与 AES-256-GCM 加密
- MCP 协议接入 Claude/Cursor/Gemini 查询财务数据

## 适用场景

- 把分散在多个以色列银行 App 的账单汇总到一个仪表盘
- 自动发现订阅涨价和被遗忘的周期扣款
- 通过 WhatsApp 每日接收消费摘要
- 用自然语言向 AI 助手查询自己的消费情况

## 场景标签

 · 领域:个人理财/金融工具

## 证据(README 行号)

> L3:  Your Personal Finance Command Center for Israeli Banking
> L73: Ask questions about your finances in plain language. Bring your own AI provider — any OpenAI-compatible API works (
> L206: - **Docker** (recommended) OR Node.js 26+ with PostgreSQL 16+

## 星数曲线

```mermaid
xychart-beta
    title "enudler/nudlers 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-26"]
    y-axis "stars" 30 --> 33
    line [31, 32, 31, 32, 32]
```

2026-11-27 31 → 2026-12-26 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a61d603bc6f4` · [字段定义](../../DATASET.md)*
