# OfinTech/ofinTech-Desk

⭐ 115 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/OfinTech/ofinTech-Desk) · [官网](https://ofintech.ai/) · 组织维护

**面向财务/会计团队的溯源型 AI 工作区**

桌面应用（另含可选 Team Server）：读取总账、电子表格、文档与收件箱，用代码做算术计算，将数字连同来源填入用户自己的 Excel/Word 文件。助手回答逐条列出工具结果中未出现的数字（figure check），对外动作与文件修改需人工审批，记忆条目须人工确认后保存。支持接入多类云端模型供应商或本地模型（Ollama/LM Studio），内置 15 个财务技能、35 个 KPI、月末结账与预测工作流，提供四种界面语言。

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

- 每个数字可追溯到来源，未经溯源的数字会被高亮或标记
- 任何外发动作与文件修改等待人工审批，记忆只提议、批准后保存
- 接入 OpenAI/Anthropic/Gemini/DeepSeek 等云供应商或 Ollama/LM Studio 本地模型
- 独立审阅模型对生成的 workbook 逐项标注

## 适用场景

- 月末结账：生成建议分录、银行对账并打分就绪度
- 把上月报表模板自动填数并保留公式与样式
- 按部门/项目追踪成本中心并对照预算
- 跨文档、会话、记忆与数据的统一检索（含内置 OCR）

## 场景标签

`AI 助手` `工作流自动化` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An open-source AI workspace for finance and accounting teams, in which every figure is traced to its source.
> L21: model: a cloud provider with your own key, or a local model.
> L46: |**Any model**|Bring your own key: OpenAI, Anthropic, Google Gemini, DeepSeek, Mistral, Groq, OpenRouter, xAI, Toge

## 星数曲线

```mermaid
xychart-beta
    title "OfinTech/ofinTech-Desk 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-28"]
    y-axis "stars" 84 --> 117
    line [86, 87, 89, 104, 108, 109, 110, 111, 113, 114, 115, 115]
```

2026-12-05 86 → 2026-12-28 115（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `db73dbcc611c` · [字段定义](../../DATASET.md)*
