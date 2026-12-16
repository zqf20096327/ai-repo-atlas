# Azure-Samples/azure-finops-agent

⭐ 47 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Azure-Samples/azure-finops-agent) · [官网](https://azure-finops-agent.com/) · 组织维护

**面向 Azure 用户的 FinOps/InfraOps AI 代理，对话式完成成本评估与治理**

开源 Azure AI 代理应用：用自然语言提问 AI 治理、AI 成本与 Azure 支出，回答来自 Microsoft 文档与 Azure 实时价格 API，并展示每个回答背后的调用来源。连接自有租户后可分析成本、给出节省建议、对 FinOps 成熟度打分，并生成 Azure CLI/PowerShell/Bicep/ARM 修复脚本，破坏性操作在代码中阻止、只生成脚本由用户审核。.NET API + Vue 3 SPA 架构，通过 azd 一键部署到 Azure App Service 容器，23 个实时 AI 场景评测通过才放行部署。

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

- 16 个工具的工具目录与可核查的调用来源展示
- 连接租户后提供成本分析、节省建议与 FinOps 成熟度评分
- 删除等破坏性操作在代码中阻止，脚本需用户审核执行
- 23 个实时 AI 场景评测作为部署门禁

## 适用场景

- 对话式获取 Azure 成本分析与节省建议
- 对 Azure 环境做 FinOps 成熟度评估并生成报告
- 查询 AI 产品计费方式与成本预测
- 上传成本导出文件生成图表与报告

## 场景标签

`数据分析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: Azure FinOps Agent is an open-source AI agent for Azure. Ask it in plain words how to govern your AI agents, how to
> L114: The app runs as one Linux container on Azure App Service. The Azure Developer CLI provisions Azure Container Regis

## 星数曲线

```mermaid
xychart-beta
    title "Azure-Samples/azure-finops-agent 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 38 --> 48
    line [39, 40, 43, 46, 47, 47]
```

2026-11-17 39 → 2026-12-16 47（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d475365d91c9` · [字段定义](../../DATASET.md)*
