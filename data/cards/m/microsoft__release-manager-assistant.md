# microsoft/release-manager-assistant

⭐ 28 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/release-manager-assistant) · 组织维护

**为发布经理提供 AI 多智能体编排的发布流程助手**

微软出品的解决方案加速器：以规划智能体为核心，协调 JIRA 智能体、Azure DevOps 智能体（经 MCP 接入）、可视化智能体（代码解释器生成图表）与回退智能体，整合发布规划、依赖映射、发布健康评估与时间线预测。依赖 Azure 订阅、Azure OpenAI 与 AI Foundry（仅支持 BYOAI），通过 azd 部署到用户自己的 Azure 订阅；需 Python 3.12、Docker 与 Node.js 20+。含模拟数据的 MCP Server 可在无 JIRA/DevOps 环境下运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体编排：规划智能体按意图路由至 JIRA/DevOps/可视化/回退智能体
- 经 MCP 标准化接入 Azure DevOps，支持工具自动发现，附合成数据 MCP Server
- 代码解释器生成交互式图表，跨发布追踪与过滤
- 基于用户确认的安全更新机制

## 适用场景

- 整合 JIRA 与 Azure DevOps 数据做发布就绪度评估
- 生成发布健康与时间线预测报告
- 跨多个发布查询并可视化工作项与构建数据

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: The **Release Manager Assistant (RMA)** is a solution accelerator designed to augment release managers with AI-driv
> L19: - **Multi-Agent Orchestration System**: Intelligent planning agent that coordinates between:
> L40: - **Access to Azure OpenAI and Azure AI Foundry** services (⚠️REQUIRED⚠️ - *we only support BYOAI scenarios current

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/release-manager-assistant 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-06", "2026-12-22"]
    y-axis "stars" 27 --> 30
    line [29, 28, 28]
```

2026-11-23 29 → 2026-12-22 28（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9b6463b0dc70` · [字段定义](../../DATASET.md)*
