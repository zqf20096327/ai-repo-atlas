# stigmer/stigmer

⭐ 162 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/stigmer/stigmer) · [官网](https://stigmer.ai) · 组织维护

**给产品内嵌 AI agent 的自托管后端**

Stigmer 以数据库式的部署形态运行在应用之后，为每个终端客户提供一个独立计算机环境中的 agent，可长时间执行任务、行动前请求确认，并做多租户数据隔离。核心概念包括 YAML 定义的 Agent、Environment、Session、Vault 密钥管理与多渠道接入；自带执行沙箱与 MCP server，可安装 Claude Code、Cursor、Codex 插件复用既有能力。提供 Go/TypeScript/Python/Java/React/Ink 六种 SDK，CLI 用 brew/脚本安装，支持 Docker Compose 与 Kubernetes，当前处于 Beta 阶段。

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

- 每个客户独立 agent 计算机环境，多租户数据隔离
- 自带执行沙箱与 MCP server，支持安装 Claude Code/Cursor/Codex 插件
- Go/TypeScript/Python/Java/React/Ink 六种 SDK，React 提供 AgentChat 组件
- 所有版本均使用用户自己的模型 provider key，不自研模型

## 适用场景

- 在自己的应用中为每个客户提供长时间运行的 agent 任务能力
- 自托管部署 agent 后端并保留数据所有权
- 复用团队已有的 agent 插件、skills 与 MCP server 接入业务系统

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The open-source backend for the agents in your product.** It runs behind
> L52: Your app calls Stigmer, and Stigmer runs the agent on your model provider. Each
> L82: Stigmer also ships its own MCP server, which exposes Stigmer's resources to

## 星数曲线

```mermaid
xychart-beta
    title "stigmer/stigmer 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 33 --> 173
    line [44, 46, 59, 60, 64, 110, 115, 116, 130, 132, 133, 134, 142, 147, 150, 151, 154, 155, 157, 158, 161, 162]
```

2026-12-02 44 → 2026-12-31 162（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e8bf6faa8b28` · [字段定义](../../DATASET.md)*
