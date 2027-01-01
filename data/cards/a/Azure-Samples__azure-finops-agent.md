# Azure-Samples/azure-finops-agent

⭐ 49 · C# · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Azure-Samples/azure-finops-agent) · [官网](https://azure-finops-agent.com/) · 组织维护

**连接 Azure 租户的对话式 FinOps 智能体：成本治理与节省建议**

面向 Azure 的开源 FinOps/InfraOps AI 智能体（.NET 后端 + Vue 前端，azd 部署）。用户用自然语言提问 AI 治理、AI 成本与 Azure 支出问题，智能体从 Microsoft Learn 文档与 Azure Retail Prices API 检索作答，并展示每个回答背后的调用与来源。连接租户后支持成本分项、节省项（Advisor/预留/闲置资源）、FinOps 成熟度评分、Copilot 与 GitHub 账单读取、定时任务，以及生成可审核的 CLI/PowerShell/Bicep 脚本和报告；变更需用户批准，代码层面阻止删除类操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答附带可见调用与来源、检索时间，区分账单成本与估价
- 连接 Azure 后做节省分析、FinOps 成熟度评分与评估报告
- 生成 Azure CLI/PowerShell/Bicep/ARM 脚本与 Excel/CSV/HTML 交付物，24 小时可下载
- 删除类破坏性操作在代码中阻止，变更须逐条批准

## 适用场景

- 向智能体询问 Azure 服务价格并估算架构月成本
- 连接租户后找出可节省的开销并生成整改脚本
- 对订阅做 Crawl/Walk/Run FinOps 成熟度评估
- 跟踪 Microsoft 365 Copilot 与 GitHub Copilot 的用量与账单

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: Azure FinOps Agent is an open-source AI agent for Azure. Ask it in plain words how to govern your AI agents, how to
> L64: - **Spend:** costs by service, subscription, resource group, tag and region, with forecasts and budgets.
> L71: - **Deliverables:** charts, Excel and CSV reports, HTML presentations, and Azure CLI, PowerShell, Bicep or ARM scri

## 星数曲线

```mermaid
xychart-beta
    title "Azure-Samples/azure-finops-agent 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 38 --> 50
    line [39, 40, 43, 46, 47, 48, 49, 49]
```

2026-12-02 39 → 2027-01-01 49（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a986ef3ce980` · [字段定义](../../DATASET.md)*
