# jostrm/azure-enterprise-scale-ml

⭐ 53 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jostrm/azure-enterprise-scale-ml) · 组织维护

**给企业在 Azure 上部署隔离 AI 落地环境与 MLOps/GenAI 模板的工厂方案**

一个面向 Azure 的应用级落地区方案，自动化创建与管理 Dev/Stage/Prod 三环境隔离的 AI 基础设施：通过 CLI、Python SDK、Factory API、向导或 GitHub Actions/Azure DevOps 管道运行 Bicep IaC，可选启用 Foundry、Azure Machine Learning、Databricks、AI Search 等 50+ Azure 资源，配套 DataOps/MLOps/GenAIOps 模板与 147 个可复用用例模板。仅使用 GA 技术（移除 AZD/AVM），支持 Hub-Spoke 与 Virtual WAN 网络拓扑。面向企业平台团队与数据科学团队，要求已有 Azure 订阅。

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

- 一条受治理的生命周期 API 管理 Factory 创建、扩缩与删除
- Dev/Stage/Prod 三环境隔离 + 私有网络（Hub-Spoke/Virtual WAN）
- 147 个可复用用例模板覆盖 MLOps 与 GenAIOps（RAG 带引用溯源）
- 支持 Azure Government 与 Sovereign Cloud 按配置启用

## 适用场景

- 为企业多团队搭建隔离的 AI 开发生产环境
- 从 PoC 迁移到符合 WAF 的生产级 AI 应用
- 按用例模板快速搭建 RAG 或 ML 端到端方案

## 场景标签

`MLOps` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L32: Governed Microsoft Foundry, Azure Machine Learning and up to +54 Azure resources for full-stack development, isolat
> L47: - **One governed lifecycle.** Create a factory, add scale sets and projects, update or delete them through one revi
> L105: - **Supports both Github Actions or Azure Devops** as orchestrator to kick-off network calculation and the IaC (BI

## 星数曲线

```mermaid
xychart-beta
    title "jostrm/azure-enterprise-scale-ml 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 52 --> 54
    line [53, 53]
```

2026-11-07 53 → 2026-12-07 53（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cd27e7e6f97d` · [字段定义](../../DATASET.md)*
