# Kamra-PMS/kamra-pms

⭐ 126 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Kamra-PMS/kamra-pms) · [官网](https://kamrapms.com) · 组织维护

**酒店前台、预订、账务与 AI 助手于一体的开源 PMS**

基于 Frappe 构建的开源酒店物业管理系统（Apache-2.0），覆盖前台入住与房态板、客房清洁、账单与税费/夜审、餐厅 POS 与宴会、预订引擎与渠道管理适配器（Channex.io/STAAH/AioSell），并提供多国税务合规模块。AI 部分：内置 Kamra Agent 助手，支持自带各家 provider 的 API key，暴露 178 个 MCP 工具供 Claude、ChatGPT 等 MCP 客户端以员工同等权限操作前台；写入路径经统一治理函数，按角色与物业校验并记录活动日志。面向酒店、度假村、别墅与短租运营者。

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

- 178 个 MCP 工具供 Claude/ChatGPT 以员工权限操作前台
- 统一治理写入路径：AI 调用与员工操作同权限校验并记入日志
- 前台、客房清洁、账务夜审、POS、宴会、预订引擎一站式功能
- 多国税务合规包（印度 GST、沙特 ZATCA 等）

## 适用场景

- 替代按年付费的商业 PMS，自有服务器保存酒店数据
- 让 Claude 或 ChatGPT 在受控权限下代办前台操作
- 通过渠道管理适配器对接 Booking.com、Expedia、Airbnb
- 多国物业的税费与发票合规管理

## 场景标签

 · 领域:酒店管理/企业应用

## 证据(README 行号)

> L6:  A complete property management system for hotels, resorts, villas and short-term rentals.
> L98: - Kamra Agent, the in-app assistant, with action cards to check in, collect or open a folio.
> L116: - **One write path.** The desk, the REST API, Kamra Agent and MCP clients all call the same governed functions. Ea

## 星数曲线

```mermaid
xychart-beta
    title "Kamra-PMS/kamra-pms 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 64 --> 131
    line [69, 82, 84, 85, 101, 102, 104, 106, 107, 110, 112, 114, 115, 116, 117, 118, 119, 121, 124, 126, 126]
```

2026-11-07 69 → 2026-12-07 126（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6adddc56cf11` · [字段定义](../../DATASET.md)*
