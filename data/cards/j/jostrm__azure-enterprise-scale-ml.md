# jostrm/azure-enterprise-scale-ml

⭐ 53 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jostrm/azure-enterprise-scale-ml) · 组织维护

**面向企业团队的 Azure AI 着陆区与 MLOps/GenAIOps 工厂模板**

在 Azure 上部署治理化 AI 着陆区的 IaC 方案：按 Dev/Stage/Prod 环境隔离，通过 Bicep 与 GitHub Actions/Azure DevOps 流水线自动创建 Foundry、Azure Machine Learning、Databricks 等项目资源，支持订阅自动分发（subscription vending）与通过 CLI/Python SDK/API 管理工厂生命周期。附带 147 个 DataOps/MLOps/GenAIOps 用例模板，含私有联网的 Agent Chat 部署。仅使用 GA 的 Azure CLI，不采用 AZD/AVM；需已配置的模型、Entra 登录与专用网络连接，Factory 部署为前置条件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个生命周期 API（CLI/SDK/向导/Azure Function）创建、更新、删除工厂项目
- +54 个可开关的 Azure 资源按 enable 配置增减
- 147 个可复用用例模板覆盖 DataOps、MLOps 与 GenAIOps
- Hub-spoke 或 Virtual WAN 私有端点网络，按团队隔离

## 适用场景

- 为企业多团队搭建隔离的 Dev/Stage/Prod AI 开发环境
- 从 PoC 迁移到生产就绪的 MLOps/GenAIOps 流水线
- 以私有网络方式部署带引用证据的 RAG 问答应用
- 按团队自动分发订阅并集中治理监控与安全

## 场景标签

`MLOps` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L31:  Private, WAF-aligned full stack landing zones with AI on Azure, used since 2019.
> L51: - **One governed lifecycle.** Create a factory, add scale sets and projects, update or delete them through one revi
> L99: The *Factory project* can have 1 or many resources *ENABLED=True* to get a *GenAI* with *Machine Learning* baseline

## 星数曲线

```mermaid
xychart-beta
    title "jostrm/azure-enterprise-scale-ml 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 52 --> 54
    line [53, 53]
```

2026-11-20 53 → 2026-12-19 53（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0905d3c272d6` · [字段定义](../../DATASET.md)*
