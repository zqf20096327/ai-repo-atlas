# Kamra-PMS/kamra-pms

⭐ 191 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Kamra-PMS/kamra-pms) · [官网](https://kamrapms.com) · 组织维护

**开源酒店 PMS：前台/客房/账务/POS 一体，支持 AI 接管前台**

基于 Frappe 框架的开源酒店物业管理系统，Apache-2.0 许可、无许可费，覆盖前台入住与房态图、客房清洁、账单与税务、餐厅 POS、宴会管理、收益报告与自建预订引擎，内置针对多国税制的 country packs。AI 部分：内置 Kamra Agent 助手与 178 个 MCP 工具，使 Claude、ChatGPT 等 MCP 客户端可在员工同等权限与审计规则下执行前台操作；价格始终由 Kamra 计价代码计算。提供 Cloud、Frappe Cloud、Docker 与 Bench 四种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 178 个 MCP 工具，Claude/ChatGPT 可按员工权限操作前台
- 560+ REST 端点；预订、税率、押金由 Kamra 计价代码统一计算
- 支持 eZee/Cloudbeds CSV 预设导入，兼容 Channex.io/STAAH/AioSell 渠道管理器
- 内置 13+ 国家税务合规模包（GST/VAT/ZATCA 等）

## 适用场景

- 替代按年付费的商业酒店 PMS，自持数据
- 让 AI 助手在权限与审计约束下执行入住、收款等前台操作
- 面向多国物业按国家套包处理税务与发票合规

## 场景标签

 · 领域:酒店/物业管理软件

## 证据(README 行号)

> L32: Kamra is that PMS. It is open source under Apache-2.0, so every feature is in the free app: no editions, no locked 
> L97: **AI and MCP**
> L109: - **Kamra Agent** is built in and on by default. Bring your own key from OpenAI, Gemini, Groq, OpenRouter, Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "Kamra-PMS/kamra-pms 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 110 --> 198
    line [117, 118, 119, 121, 124, 126, 128, 131, 135, 137, 138, 139, 140, 142, 143, 144, 145, 146, 181, 183, 191]
```

2026-12-01 117 → 2026-12-31 191（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `281f824481fb` · [字段定义](../../DATASET.md)*
