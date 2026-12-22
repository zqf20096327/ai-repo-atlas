# microsoft/MultiAgent-Accelerator

⭐ 10 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/microsoft/MultiAgent-Accelerator) · 组织维护

**面向开发者的 Azure 多智能体编排参考架构**

基于 Microsoft Agent Framework、A2A 协议与 MCP 构建的多智能体编排参考架构，部署于 AKS 或 Azure Container Apps。Orchestrator 通过 A2A AgentCard 发现代理并按关键词路由任务，同时支持 A2A Simple 与 JSON-RPC 两种格式；示例包含 Travel Agent（旅行规划、汇率换算）及部署在 GCP Cloud Run 的 Burger/Pizza 订餐代理，配 Streamlit UI 交互。前置要求 Azure 订阅、Azure CLI、kubectl、Docker 与 Python 3.11+，通过脚本或 GitHub Actions 部署。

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

- Orchestrator 通过 A2A AgentCard 发现代理并按能力路由任务
- 双协议支持：A2A Simple 格式与 A2A SDK JSON-RPC 2.0
- 多云代理集成：AKS/ACA 与 GCP Cloud Run 代理协同
- 凭据存于 Key Vault，使用 Azure Managed Identity 认证

## 适用场景

- 搭建企业级多智能体协作系统的参考架构
- 通过 A2A 协议集成跨云（Azure/GCP）的智能代理
- 用 MCP 工具扩展代理的实时数据能力（如汇率查询）

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6: A production-ready multi-agent orchestration system built with **Microsoft Agent Framework (MAF)**, **Agent-to-Agent
> L20: - **Orchestrator** (AKS or ACA): Routes tasks to appropriate agents using A2A protocol
> L55: - **Microsoft Agent Framework (MAF)**: Agent orchestration and communication

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/MultiAgent-Accelerator 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f3dd281f91b9` · [字段定义](../../DATASET.md)*
