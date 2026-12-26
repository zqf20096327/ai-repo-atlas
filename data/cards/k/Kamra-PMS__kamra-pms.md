# Kamra-PMS/kamra-pms

⭐ 146 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Kamra-PMS/kamra-pms) · [官网](https://kamrapms.com) · 组织维护 · 中文 README

**免费开源酒店 PMS：前台、账务、客房、POS 一体管理，支持 AI 操作前台**

基于 Frappe 构建的酒店物业管理系统，覆盖前台入住/退房、房间看板、客账单与税费、夜审、应收账款、餐厅 POS、客房清洁、宴会管理、自有免费预订页与渠道管理适配器（Channex.io/STAAH/AioSell），并内置 13 个国家的税务合规包。Apache-2.0 单一开源版本，无许可费与按房间计费。AI 部分：内置 Kamra Agent 助手（自带 API key 接入各家模型）和 178 个 MCP 工具，使 Claude/ChatGPT 可在员工权限规则下执行前台操作；所有写入走同一套受治理的函数并记入审计日志。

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

- 178 个 MCP 工具，Claude/ChatGPT 可在员工同权限下操作前台
- 自带 API key 接入 OpenAI/Gemini/Groq/OpenRouter/Ollama/Azure 等，无加价
- 560+ REST 端点，AI 与 API 走同一受治理写入路径并记录审计
- 13 国税务合规包（GST/ZATCA/VAT 等）与多渠道管理适配器

## 适用场景

- 酒店/度假村/别墅自营替代按年付费的商业 PMS
- 让 Claude 或 ChatGPT 在受控权限下代为执行入住、收款等前台操作
- 从 eZee、Cloudbeds 等系统通过 CSV 预设迁移预订数据
- 对接 Booking.com/Expedia/Airbnb 等 OTA 渠道

## 场景标签

 · 领域:酒店/物业管理软件

## 证据(README 行号)

> L8:  And it is ready for AI: Claude or ChatGPT can work the front desk under the same rules as your staff.
> L97: **AI and MCP**
> L109: - **Kamra Agent** is built in and on by default. Bring your own key from OpenAI, Gemini, Groq, OpenRouter, Ollama,
> L116: - **One write path.** The desk, the REST API, Kamra Agent and MCP clients all call the same governed functions. Ea

## 星数曲线

```mermaid
xychart-beta
    title "Kamra-PMS/kamra-pms 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 112 --> 149
    line [115, 116, 117, 118, 119, 121, 124, 126, 128, 131, 135, 137, 138, 139, 140, 142, 143, 144, 145, 146]
```

2026-11-27 115 → 2026-12-26 146（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `952018e745fd` · [字段定义](../../DATASET.md)*
