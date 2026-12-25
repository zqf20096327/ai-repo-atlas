# erikholmberg/ai-pm-toolkit

⭐ 39 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/erikholmberg/ai-pm-toolkit) · 个人维护

**面向 AI/ML 产品经理的提示词、模板、脚本与框架合集**

为与 AI/ML 产品工作的产品经理提供的资料与工具合集：prompts 目录提供 PM 任务提示词，templates 提供 PRD/RICE/OKR 等模板，scripts 含 114 个 Python 分析脚本（实验、成本、交付速度、评估等），connectors 从 Jira、AI 网关（LiteLLM、OpenRouter）与评估平台拉取数据转为脚本可读的 CSV，另有 MCP 服务器、Claude Code 插件（sprint-review、llm-cost-review、eval-gate 三个技能）与模型定价表（含 last_verified 标注与 --check 校验）。维护者声明为个人工具集，不定期审核 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 118 个分类 Python 脚本，配样例数据与 smoke-test（114 个中 113 个无需 pip install 即可运行）
- connectors 从 Jira、LiteLLM/OpenRouter、Braintrust 等拉取数据并生成溯源 .meta.json
- 提供 Jira/Confluence/GitHub/Slack/Notion 等 MCP 服务器与 Claude Code 插件
- 定价表带 last_verified 日期与 UNVERIFIED 标注机制

## 适用场景

- 生成 PRD、RICE、技术规格等 PM 文档初稿
- 从 Jira 拉取数据做周期时间与交付速度分析
- 估算 LLM 推理成本并做 ship/no-ship 评估决策
- 准备 AI PM 技能路线图与面试

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: |**scripts/**|118 Python utilities by category: experiments, cost/ROI, delivery & velocity, adoption & health, inci
> L21: |**connectors/**|Pull data from Jira (API or CSV export — issues, sprint aggregates, burndown, status history), AI 
> L26: |**evals/**|Evaluation frameworks, scripts, and metrics for AI products, plus the ship/no-ship decision framework|

## 星数曲线

```mermaid
xychart-beta
    title "erikholmberg/ai-pm-toolkit 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-25"]
    y-axis "stars" 34 --> 40
    line [35, 37, 38, 39, 39]
```

2026-11-26 35 → 2026-12-25 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d6ededa7e711` · [字段定义](../../DATASET.md)*
