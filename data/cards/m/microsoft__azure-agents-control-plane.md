# microsoft/azure-agents-control-plane

⭐ 26 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/microsoft/azure-agents-control-plane) · 组织维护

**企业级 AI agent 全生命周期的 Azure 治理控制平面**

微软提供的参考实现：以 Azure API Management 为共享治理边界，管理企业 AI agent 从分析、设计、开发、测试到评估的全生命周期。仓库部署一个 AKS 托管的 MCP 参考后端（Python 或 TypeScript 运行时），通过 Bicep/azd 一键部署 APIM、工作负载身份、Cosmos DB、AI Foundry 等资源，并接入 Agents 365 注册表提供 agent 身份登记与集中禁用开关。定位是访问治理而非托管要求，不迁移已有 agent；SpecKit 规范驱动开发，支持三种治理模型与三级自治等级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 APIM 为统一网关治理对企业 agent/AI 服务的访问（认证、限流、遥测）
- azd up 一键部署 AKS + APIM + 工作负载身份，支持 Python/TypeScript 两种 MCP 运行时
- Agents 365 注册表提供 agent 身份清单、归属验证与集中 AI Disable Switch
- SpecKit 规范驱动：宪法、治理模型（单 agent/多 agent 编排/人工审批）与自治分级

## 适用场景

- 在不动现有 agent 托管位置的前提下统一治理其企业访问
- 为 Copilot Studio / M365 Copilot 调用的 agent API 加认证与限流
- 集中登记 agent 身份并保留管理员级停用开关
- 按 SpecKit 方法论做 agent 的分析与评估流程管理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Azure Agents Control Plane governs the complete lifecycle of enterprise AI agents: analysis, design, development
> L13: - **API-First Agent Architecture** - All agent operations flow through Azure API Management with Model Context Prot
> L31: APIM provides a common place to configure authentication, authorization, rate

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/azure-agents-control-plane 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-23 26 → 2026-12-22 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dd830ba8c18f` · [字段定义](../../DATASET.md)*
