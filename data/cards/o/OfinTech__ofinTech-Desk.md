# OfinTech/ofinTech-Desk

⭐ 115 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/OfinTech/ofinTech-Desk) · [官网](https://ofintech.ai/) · 组织维护

**面向财务会计团队的 AI 工作台：每个数字均可溯源**

开源桌面应用（附可选 Team Server），读取总账、电子表格、文档与收件箱，用代码执行算术，将数字填入用户自己的 Excel/Word 文件并为每个数字附来源；对外发送或修改操作前需人工审批。支持接入任意模型（云厂商自带密钥或本地模型），内置财务工具、15 个财务技能、35 个 KPI、预测与月末结账流程，覆盖高管/财务/会计三种角色视图。提供英语、阿拉伯语、西班牙语、法语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 答案中的每个数字溯源到账目来源，figure check 标出无出处的数字
- BYOK 接入多家云模型与 Ollama/LM Studio 本地模型，按工作区/会话/步骤选择
- 带审批机制：发邮件、跑工作流、改用户文件均需人工确认
- 15 个内置财务技能与 NPV/IRR 等财务工具，Excel/Word 文件保留原格式填数

## 适用场景

- 将总账数据填入公司自己的 Excel/Word 报告模板并附来源
- 月末结账：生成拟入账分录并经人工审批
- 从总账计算 35 个 KPI 并做逐月现金流预测
- 通过连接器对接 QuickBooks/Xero/Zoho/Odoo 等账务系统

## 场景标签

`工作流自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An open-source AI workspace for finance and accounting teams, in which every figure is traced to its source.
> L46: |**Any model**|Bring your own key: OpenAI, Anthropic, Google Gemini, DeepSeek, Mistral, Groq, OpenRouter, xAI, Toge

## 星数曲线

```mermaid
xychart-beta
    title "OfinTech/ofinTech-Desk 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 84 --> 117
    line [86, 87, 89, 104, 108, 109, 110, 111, 113, 114, 115, 115]
```

2026-12-05 86 → 2026-12-26 115（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `7b041fd47cf1` · [字段定义](../../DATASET.md)*
