# jostrm/azure-enterprise-scale-ml

⭐ 53 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/jostrm/azure-enterprise-scale-ml) · 组织维护

**Azure 上企业级 AI 落地环境的自动化部署与管理方案**

面向 Azure 公有云（可配置用于 Government/Sovereign Cloud）的应用落地环境模板：通过 Azure CLI、Bicep 与 GitHub Actions/Azure DevOps 流水线自动化创建 Dev/Stage/Prod 多环境隔离的基础设施，支持 Microsoft Foundry、Azure Machine Learning、AI Search 等 54+ 资源的开关式启用，附带 DataOps/MLOps/GenAIOps 运维模板与 147 个用例模板。部署为 Azure 资源而非本地软件，含 Agent Chat、MCP Server 等可选自动化组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 147 个可复用用例模板（agent-factory 与 ml-factory）
- +54 个 Azure 资源通过 feature flag 增量启用
- 完全私有网络部署（Private Endpoints、DNS、Hub-Spoke/VWAN）
- 只使用 GA 版 Azure CLI，移除 AZD/AVM

## 适用场景

- 为多个团队隔离部署生产级 AI/ML 开发环境
- 在 Azure 上搭建 MLOps 与 GenAIOps 全流程流水线
- 按 WAF 规范从 PoC 迁移到生产就绪的 AI 应用

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L32: Governed Microsoft Foundry, Azure Machine Learning and up to +54 Azure resources for full-stack development, isolat
> L49: - **Operating models included.** DataOps, MLOps and GenAIOps templates that run on the secure infrastructure, with 
> L69: This `Enterprise Scale Azure Factory` repo is a plug and play solution that automates the provisioning, deployment,

## 星数曲线

```mermaid
xychart-beta
    title "jostrm/azure-enterprise-scale-ml 星数(近 2 点)"
    x-axis ["2026-10-27", "2026-11-30"]
    y-axis "stars" 52 --> 54
    line [53, 53]
```

2026-10-27 53 → 2026-11-30 53（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `731a0348b30b` · [字段定义](../../DATASET.md)*
