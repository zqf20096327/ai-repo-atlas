# stigmer/stigmer

⭐ 133 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/stigmer/stigmer) · [官网](https://stigmer.ai) · 组织维护

**给产品内 AI agent 提供多租户自托管后端**

Stigmer 是嵌入应用后端的 agent 运行平台：每个终端客户获得带独立沙箱计算机的 agent，可长时间执行任务、行动前请求确认、数据按客户隔离。任务以 YAML 定义，通过 API/SDK/React 聊天组件接入应用；支持安装 Claude Code、Cursor、Codex 插件及 MCP server，提供 brew/脚本/Docker/Kubernetes 多种部署方式，开源版使用 SQLite 或 Postgres 存储，Beta 阶段，Apache 2.0 许可并有单独授权的 Enterprise 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个客户独立沙箱计算机，任务隔离与行动前确认机制
- Agent 任务以 YAML 定义，支持 channels/routines/API 多种触发方式
- 提供 Go/TypeScript/Python/Java/React/Ink 六种 SDK
- 自带 MCP server 供 IDE 访问 Stigmer 资源

## 适用场景

- 在自己的 SaaS 产品中为每个客户嵌入长时运行的 agent 功能
- 用 Docker Compose 或 Kubernetes 自托管 agent 基础设施
- 用 React SDK 快速给应用加上 agent 聊天与审批界面

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The open-source backend for the agents in your product.** It runs behind
> L52: Your app calls Stigmer, and Stigmer runs the agent on your model provider. Each
> L64: - Agent: the definition of a job,

## 星数曲线

```mermaid
xychart-beta
    title "stigmer/stigmer 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 36 --> 141
    line [44, 46, 59, 60, 64, 110, 115, 116, 130, 132, 133]
```

2026-11-29 44 → 2026-12-17 133（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `686831e883b8` · [字段定义](../../DATASET.md)*
