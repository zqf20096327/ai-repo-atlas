# OfinTech/ofinTech-Desk

⭐ 115 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/OfinTech/ofinTech-Desk) · [官网](https://ofintech.ai/) · 组织维护

**面向财务与会计团队的 AI 工作台：每个数字可溯源**

开源桌面应用，读取总账、电子表格、文档与收件箱，用代码完成算术，向用户自己的 Excel/Word 文件填充内容并标注每个数字的来源；发送邮件或更改文件前需人工审批。支持接入多种云模型（自带 API key）或本地模型；按工作区、会话和工作流步骤选择模型。提供 15 个内置财务技能、35 个 KPI、月末结账、成本中心与预测功能。单机可用一行 Docker 命令安装，Team Server 用于协作，支持四种界面语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个数字标注来源，回答中的数字做 figure check 校验
- 任意模型接入：OpenAI/Anthropic/Gemini/DeepSeek 等云供应商或 Ollama/LM Studio 本地模型
- 审批机制：对外发送与文件修改须人工批准，记忆仅提议不自动保存
- 15 个内置财务技能与 35 个标准 KPI，支持月末结账与现金流预测

## 适用场景

- 会计团队从总账生成报表、KPI 和月末结账分录
- 让助手填写公司自己的 Excel/Word 模板并保留每个数字的出处
- 通过 Open Accounting Connector 连接 QuickBooks/Xero/Odoo 等账务系统（只读）

## 场景标签

`数据分析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An open-source AI workspace for finance and accounting teams, in which every figure is traced to its source.
> L46: |**Any model**|Bring your own key: OpenAI, Anthropic, Google Gemini, DeepSeek, Mistral, Groq, OpenRouter, xAI, Toge
> L52: |**Approvals**|Every action that leaves the workspace, and every edit to your own files, waits for a person with th

## 星数曲线

```mermaid
xychart-beta
    title "OfinTech/ofinTech-Desk 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2027-01-01"]
    y-axis "stars" 84 --> 117
    line [86, 87, 89, 104, 108, 109, 110, 111, 113, 114, 115, 115]
```

2026-12-05 86 → 2027-01-01 115（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `5d02799f624c` · [字段定义](../../DATASET.md)*
