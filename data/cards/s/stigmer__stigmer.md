# stigmer/stigmer

⭐ 150 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/stigmer/stigmer) · [官网](https://stigmer.ai) · 组织维护

**给产品内嵌 AI agent 提供的开源后端，支持自托管**

作为应用后端运行：每个终端客户获得一个带有独立沙盒计算机的 agent，可长时间执行任务并在行动前请求批准，客户数据相互隔离。Agent 任务以 YAML 定义，支持多租户隔离（Vaults/组织/角色），并提供 Go/TypeScript/Python/Java/React/Ink 六种 SDK 与 MCP server。提供 brew、shell 脚本、Docker、Kubernetes 等安装方式；开源版支持单组织，Enterprise 版需年度许可，Cloud 版为托管平台。所有版本均使用用户自己的模型 provider key，项目自身不运行模型。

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

- 每个客户独立沙盒计算机与数据隔离的多租户 agent 运行
- YAML 定义 agent 任务，附带 MCP server 暴露资源给 AI IDE
- 6 种 SDK（含 React AgentChat 组件）与 gRPC 后端接口
- brew/Docker Compose/Kubernetes operator 多种部署路径

## 适用场景

- 在自己的 SaaS 产品中为每个客户嵌入一个可执行任务的 agent
- 自托管运行 agent 后端并保留完整数据所有权
- 复用团队已有的 Claude Code/Cursor 插件与 MCP 服务器
- 用 React SDK 快速给应用加上 agent 聊天与审批界面

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The open-source backend for the agents in your product.** It runs behind
> L52: Your app calls Stigmer, and Stigmer runs the agent on your model provider. Each
> L82: Stigmer also ships its own MCP server, which exposes Stigmer's resources to

## 星数曲线

```mermaid
xychart-beta
    title "stigmer/stigmer 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 34 --> 160
    line [44, 46, 59, 60, 64, 110, 115, 116, 130, 132, 133, 134, 142, 147, 150, 150]
```

2026-11-29 44 → 2026-12-23 150（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `150f5cdaf16e` · [字段定义](../../DATASET.md)*
