# Azure/agent-landing-zone

⭐ 1,205 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Azure/agent-landing-zone) · [官网](https://aka.ms/agentlz) · 组织维护

**在 Azure 上为 AI agent 应用部署安全基础设施的 landing zone**

微软 Azure 提供的 landing zone 模板，用于在 Microsoft Foundry 上部署 AI agent 应用，基于 Azure Developer CLI（azd）模板与 Bicep IaC。支持三种部署路径：完整栈（基础设施加默认 agent 应用）、仅基础设施、以及在基础之上部署自定义应用。内置 Zero-Trust 私有网络参考架构、可观测性，组件版本通过 manifest.json 固定；配套 UI、编排器、可选数据摄取与 MCP 服务器等组件仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种部署模式：完整栈 / 仅基础设施 / 自定义应用
- 基于 Bicep 的 IaC 与 azd 模板交付
- Zero-Trust 私有网络部署参考架构
- 组件版本通过 manifest.json 固定

## 适用场景

- 在企业 Azure 环境中搭建 AI agent 应用的安全基础架构
- 私有网络环境下部署 Microsoft Foundry agent 应用
- 在现成基础设施上部署自己的 agent 应用

## 场景标签

 · 领域:云计算/基础设施即代码

## 证据(README 行号)

> L5: Secure, enterprise-ready landing zone for deploying AI agent applications on Microsoft Foundry.
> L12: > **GPT-RAG has evolved into Agent Landing Zone.** Same project, broader scope: infrastructure and applications for
> L24: ## Deploy

## 星数曲线

```mermaid
xychart-beta
    title "Azure/agent-landing-zone 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-21", "2026-12-27", "2027-01-02"]
    y-axis "stars" 1202 --> 1206
    line [1204, 1203, 1204, 1205, 1205]
```

2026-12-03 1,204 → 2027-01-02 1,205（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f9c266351050` · [字段定义](../../DATASET.md)*
