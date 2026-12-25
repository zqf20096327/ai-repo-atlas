# microsoft/Agent365-nodejs

⭐ 24 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/microsoft/Agent365-nodejs) · 组织维护

**面向开发者的 Microsoft 365 平台 Agent SDK 扩展包**

Microsoft Agent 365 SDK 的 Node.js/TypeScript monorepo，在 Microsoft 365 Agents SDK 基础上扩展通知服务、运行时工具与 MCP 工具集成，覆盖 M365、Teams、Copilot Studio、Webchat 等平台。包含 notifications/runtime/tooling 三个核心包及 Claude、LangChain、OpenAI 工具扩展包。v3 处于 preview 阶段且含破坏性变更；可观测性四个包已退役，迁移到 Microsoft OpenTelemetry distro。要求 Node.js 22.12.0+，通过 npm 消费或 pnpm 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供通知、运行时、工具（含 MCP 集成）三类 SDK 包
- 含 Claude/LangChain/OpenAI 三套工具扩展包
- npm 包统一以 @microsoft/agents-a365 前缀发布

## 适用场景

- 在 Teams/M365/Copilot Studio 平台构建企业 Agent 应用
- 为 Agent 接入 MCP 工具服务器并管理连接生命周期
- 为 Agent 应用添加用户通知能力

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L26: The Microsoft Agent 365 SDK extends the Microsoft 365 Agents SDK with enterprise-grade notifications, runtime utili
> L88: - **packages/agents-a365-tooling**: Microsoft Agent 365 Tooling SDK - Agent tooling and MCP integration

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Agent365-nodejs 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2d21b73987a3` · [字段定义](../../DATASET.md)*
