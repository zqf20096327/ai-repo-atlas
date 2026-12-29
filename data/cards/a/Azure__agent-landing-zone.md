# Azure/agent-landing-zone

⭐ 1,205 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Azure/agent-landing-zone) · [官网](https://aka.ms/agentlz) · 组织维护

**在 Azure 上部署 AI 代理应用的安全企业级落地架构**

基于 Microsoft Foundry 与 Microsoft Agent Framework 的落地 zone 项目，为在 Azure 上部署 AI 代理应用提供基础设施与应用两条部署路径：全栈部署（基础设施+默认代理应用）、仅基础设施、以及在基础上部署自定义应用。面向私网部署提供独立参考架构，内含 Zero-Trust 网络、可观测性与 IaC（Bicep）。组件版本通过 manifest.json 固定，包含 UI、Orchestrator、可选的 Ingestion 与 MCP Server 等子仓库，使用 Azure Developer CLI 部署。由 GPT-RAG 项目演进而来。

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

- 三种部署模式：全栈 / 仅基础设施 / 自定义应用
- 基于 Microsoft Foundry 与 Agent Framework 构建
- 提供私网部署的独立参考架构与 Bicep IaC
- 组件版本通过 manifest.json 固定

## 适用场景

- 在 Azure 上为代理应用搭建安全的企业基础设施
- 在已有的落地基础上部署自己的代理应用
- 参考私网代理应用架构做部署规划

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: Secure, enterprise-ready landing zone for deploying AI agent applications on Microsoft Foundry.
> L25: - Full stack — Deploy the infrastructure and default agent application.
> L12: > **GPT-RAG has evolved into Agent Landing Zone.** Same project, broader scope: infrastructure and applications for

## 星数曲线

```mermaid
xychart-beta
    title "Azure/agent-landing-zone 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-21", "2026-12-27", "2026-12-29"]
    y-axis "stars" 1202 --> 1206
    line [1204, 1203, 1204, 1205, 1205]
```

2026-11-30 1,204 → 2026-12-29 1,205（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `34b511708b82` · [字段定义](../../DATASET.md)*
