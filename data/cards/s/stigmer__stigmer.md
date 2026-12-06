# stigmer/stigmer

⭐ 59 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/stigmer/stigmer) · [官网](https://stigmer.ai) · 组织维护

**给产品内 AI agent 提供多租户自托管后端运行环境**

以 CLI/服务形式部署在本应用之后的 agent 运行后端：每个终端客户获得独立沙箱计算机执行长时任务，产入产出的文件与对话按客户隔离。Agent 用 YAML 定义，支持安装 Claude Code/Cursor/Codex 插件携带 skills、hooks、subagents 与 MCP server，内置 MCP server 暴露资源给 IDE。提供 Go/TypeScript/Python/Java/React/Ink 六种 SDK，开源版用 SQLite/Postgres 单组织，另有 Enterprise（license key）与 Cloud 托管版；所有版本均在用户自己的模型密钥上运行，本产品不运行模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每客户独立沙箱环境与数据隔离的多租户 agent 运行
- 复用 Claude Code、Cursor、Codex 插件（skills/hooks/subagents/MCP servers）
- Go/TypeScript/Python/Java/React/Ink 六种 SDK，React SDK 提供 AgentChat 组件
- brew/curl 脚本/Docker Compose/Kubernetes operator 多种部署方式

## 适用场景

- 为自己的 SaaS 产品给每个客户接入一个可执行任务的 agent
- 用自建模型密钥自托管运行 agent，数据不出自有基础设施
- 在应用 UI 中嵌入现成的 agent 聊天与审批界面

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The open-source backend for the agents in your product.** It runs behind
> L52: Your app calls Stigmer, and Stigmer runs the agent on your model provider. Each
> L82: Stigmer also ships its own MCP server, which exposes Stigmer's resources to

## 星数曲线

```mermaid
xychart-beta
    title "stigmer/stigmer 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 43 --> 60
    line [44, 46, 59, 59]
```

2026-11-29 44 → 2026-12-06 59（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `680d6c77fa73` · [字段定义](../../DATASET.md)*
