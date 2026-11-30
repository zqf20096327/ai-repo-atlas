# OfinTech/ofinTech-Dask

⭐ 79 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/OfinTech/ofinTech-Dask) · [官网](https://ofintech.ai/) · 组织维护

**财务会计团队的 AI 工作台：数字溯源到原始凭证**

面向财务与会计团队的开源桌面应用（另含可选 Team Server）：读取总账、电子表格、文档与收件箱，在代码中完成算术，将结果填入用户自己的 Excel/Word 文件，每个数字标注来源；发送邮件或变更数据前需人工审批。内置 15 项财务技能、35 个 KPI、月末结账、预测与成本中心功能；模型可自选（云厂商 key 或 Ollama/LM Studio 本地模型），按工作区/会话/工作流步骤切换。提供 Apache-2.0 许可、Docker 一行安装与桌面安装包。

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

- 回答中每个数字溯源到工具结果、消息或已存记忆，figure check 标出无来源数字
- 支持 OpenAI、Anthropic、Gemini、DeepSeek 等云厂商及 Ollama/LM Studio 本地模型，可按工作区/会话/步骤选择
- 填入用户自有 Excel/Word 模板并保留版式与公式，每个新数字匹配来源
- 发送/变更前强制人工审批，持久记忆需人工批准才保存

## 适用场景

- 让 AI 助手基于自有总账回答经营问题并给出可追溯数字
- 月末结账、银行对账与差异分析的人工审批流程
- 将 AI 结果填入公司自有报表模板并保留版本
- 接入 QuickBooks/Xero/Odoo 等记账系统做只读分析

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  An open-source AI workspace for finance and accounting teams, in which every figure is traced to its source.
> L17: OfinTech Desk reads your ledger, spreadsheets, documents and inbox, does the arithmetic in code, fills in your own
> L44: |**Any model**|Bring your own key: OpenAI, Anthropic, Google Gemini, DeepSeek, Mistral, Groq, OpenRouter, xAI, Toge

## 星数曲线

```mermaid
xychart-beta
    title "OfinTech/ofinTech-Dask 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 0 --> 86
    line [3, 4, 45, 53, 57, 68, 70, 73, 76, 79]
```

2026-11-18 3 → 2026-11-30 79（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `fad23f4f071d` · [字段定义](../../DATASET.md)*
