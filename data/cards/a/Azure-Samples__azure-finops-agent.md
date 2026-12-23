# Azure-Samples/azure-finops-agent

⭐ 48 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Azure-Samples/azure-finops-agent) · [官网](https://azure-finops-agent.com/) · 组织维护

**Azure 财务运营 AI 代理：对话完成成本治理与评估**

面向 Azure 的开源 AI 代理（Azure-Samples 官方示例），用户用自然语言提问 AI 治理、AI 支出与 Azure 成本问题，代理基于 Microsoft Learn 文档与 Azure Retail Prices API 回答，并展示答案背后的每次调用与来源。连接 Azure 租户后可读取自身成本、预算与资源，输出节约建议、FinOps 成熟度评分（Crawl/Walk/Run）、Excel/CSV/HTML 报告及 Azure CLI/PowerShell/Bicep/ARM 修复脚本；变更需用户批准，删除等破坏性操作在代码层被阻止。前端 Vue，后端 .NET，可 azd 部署到用户自己的 Azure 订阅。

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

- 回答附带可见的调用清单、来源与取数时间，缺失数据明示而非显示为零
- 连接租户后输出成本/节约/成熟度三类分析与 FinOps Foundation 评估报告
- 生成可审查的 Azure CLI、PowerShell、Bicep 或 ARM 脚本，删除操作被代码阻止
- 支持定时任务（每日成本摘要、预算守护、异常监控）与 Copilot 支出分析（预览）

## 适用场景

- 用一次对话替代多周的 Azure FinOps 成熟度评估并生成汇报材料
- 预算与封顶组织内各团队的 AI（Copilot/Foundry）支出
- 对三层应用等架构做区域与定价的成本估算
- 上传成本导出文件并生成 Top 服务图表与节约建议

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: Azure FinOps Agent is an open-source AI agent for Azure. Ask it in plain words how to govern your AI agents, how to
> L62: The start page's third section becomes **Optimize Azure** and starts with *Where can I save money?* and a *FinOps a
> L66: - **Maturity:** a Crawl, Walk and Run FinOps score, with the evidence behind each rating, and a FinOps Foundation a

## 星数曲线

```mermaid
xychart-beta
    title "Azure-Samples/azure-finops-agent 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-23"]
    y-axis "stars" 38 --> 49
    line [39, 40, 43, 46, 47, 48, 48]
```

2026-11-24 39 → 2026-12-23 48（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `99654ac429f5` · [字段定义](../../DATASET.md)*
