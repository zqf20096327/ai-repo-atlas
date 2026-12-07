# microsoft/Agent365-python

⭐ 43 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/microsoft/Agent365-python) · 组织维护

**为企业在 M365/Teams/Copilot 等平台构建 agent 的 Python SDK**

微软官方的 Agent 365 Python SDK，在 Microsoft 365 Agents SDK 基础上扩展三个模块：通知（用户通知服务与模型）、运行时（agent 运行核心工具与扩展）、工具链（开发工具及 MCP 集成）。面向在 M365、Teams、Copilot Studio、Webchat 上构建生产级 agent 的开发者，通过 PyPI 发布 microsoft-agents-a365 前缀的包，并提供 Agent Framework、Azure AI Foundry、Google ADK、OpenAI、Semantic Kernel 的工具扩展。项目处于活跃开发阶段；可观测性包已迁移至 Microsoft OpenTelemetry Distro，非直接替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三个核心模块：Notifications、Runtime、Tooling（含 MCP 集成）
- 提供 Agent Framework / Azure AI Foundry / Google ADK / OpenAI / Semantic Kernel 五种工具扩展
- 包通过 PyPI 公共源发布，前缀 microsoft-agents-a365
- 可观测性包已移出本仓库，迁移至 microsoft-opentelemetry

## 适用场景

- 为 Teams 和 M365 平台开发企业级通知型 agent
- 在 Copilot Studio 或 Webchat 场景接入 agent 运行时工具
- 基于 OpenAI / Semantic Kernel 等框架集成 agent 工具链

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: The Microsoft Agent 365 SDK extends the Microsoft 365 Agents SDK with enterprise-grade notifications, runtime utili
> L21: - **Runtime**: Core utilities and extensions for agent runtime operations
> L91: - **libraries/microsoft-agents-a365-tooling**: Microsoft Agent 365 Tooling SDK - Agent tooling and MCP integration

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Agent365-python 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-07"]
    y-axis "stars" 40 --> 44
    line [41, 43, 43]
```

2026-11-06 41 → 2026-12-07 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `108146d4287b` · [字段定义](../../DATASET.md)*
