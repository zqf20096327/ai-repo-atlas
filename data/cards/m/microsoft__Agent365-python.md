# microsoft/Agent365-python

⭐ 44 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/Agent365-python) · 组织维护

**面向企业开发者的 M365/Teams Agent 构建 Python SDK**

Microsoft Agent 365 SDK 的 Python 实现，在 Microsoft 365 Agents SDK 之上扩展三块能力：通知服务与模型、Agent 运行时工具、面向开发者的工具库。包含七个 v3 包，并为 Agent Framework、Azure AI Foundry、Google ADK、OpenAI 提供工具扩展连接器，用于在 M365、Teams、Copilot Studio 与 Webchat 上构建生产级 Agent。通过 PyPI 分发（包名前缀 microsoft-agents-a365）；可观测性包已移除，改用 Microsoft OpenTelemetry Distro，升级到 3.0 需按迁移说明处理 Semantic Kernel 与 Foundry 适配。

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

- 七个 v3 包覆盖 Notifications、Runtime、Tooling 及四个框架扩展
- 提供 Azure AI Foundry、Google ADK、OpenAI、Agent Framework 的工具扩展
- MCP 服务器按轮次注册与连接清理的运行时机制
- 从源码用 uv 构建并运行发布产物校验脚本

## 适用场景

- 在 Teams/M365/Copilot Studio 上构建企业 Agent 应用
- 为 Agent 接入用户通知服务
- 为 Foundry/ADK/OpenAI 应用附加 Agent365 工具能力

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: The Microsoft Agent 365 SDK extends the Microsoft 365 Agents SDK with enterprise-grade notifications, runtime utili
> L40: Python v3 has seven packages: Notifications, Runtime, Tooling, and the Agent Framework, Azure AI Foundry, Google AD

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Agent365-python 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-24"]
    y-axis "stars" 42 --> 45
    line [43, 44, 44]
```

2026-11-25 43 → 2026-12-24 44（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `80c0f943a9eb` · [字段定义](../../DATASET.md)*
