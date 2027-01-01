# Kamra-PMS/kamra-pms

⭐ 192 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Kamra-PMS/kamra-pms) · [官网](https://kamrapms.com) · 组织维护

**面向酒店/度假村/民宿的开源免费 PMS，内置 AI 助手与 MCP**

基于 Frappe 构建的酒店物业管理系统，Apache-2.0 许可，无许可费与按房间计费，覆盖前台、预订引擎、账单与税务、餐厅 POS、客房清洁、宴会、收益报告及多国税务合规模块。AI 部分：内置 Kamra Agent 助手（自带 API key，支持多家模型提供商）与 178 个 MCP 工具，使 Claude/ChatGPT 以员工同等权限操作前台；所有写入经同一治理函数校验并记入活动日志。提供 Cloud 托管、Frappe Cloud、Docker、Bench 四种安装方式。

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

- 178 个 MCP 工具供 Claude/ChatGPT 等 MCP 客户端调用
- 内置 Kamra Agent 助手，自带 OpenAI/Gemini/Groq/OpenRouter/Ollama 等 key
- 前台、预订引擎、账单税控、POS、客房清洁、宴会全模块开源
- 按国家内置税务合规包（印度 GST、沙特 ZATCA、中国支付宝/微信支付等）

## 适用场景

- 独立酒店替代按年付费的商业 PMS 并自持数据
- 让 Claude 或 ChatGPT 以受控权限代管前台操作
- 多国物业统一管理并按属地应用税务/发票规则
- 通过渠道管理器对接 Booking.com、Expedia、Airbnb 等 OTA

## 场景标签

 · 领域:酒店业/企业管理软件

## 证据(README 行号)

> L6:  A complete property management system for hotels, resorts, villas and short-term rentals.
> L97: **AI and MCP**
> L116: - **One write path.** The desk, the REST API, Kamra Agent and MCP clients all call the same governed functions. Ea

## 星数曲线

```mermaid
xychart-beta
    title "Kamra-PMS/kamra-pms 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 111 --> 199
    line [118, 119, 121, 124, 126, 128, 131, 135, 137, 138, 139, 140, 142, 143, 144, 145, 146, 181, 183, 191, 192]
```

2026-12-02 118 → 2027-01-01 192（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7e69056fbb91` · [字段定义](../../DATASET.md)*
