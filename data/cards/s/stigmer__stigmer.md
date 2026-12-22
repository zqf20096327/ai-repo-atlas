# stigmer/stigmer

⭐ 150 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/stigmer/stigmer) · [官网](https://stigmer.ai) · 组织维护

**给产品内嵌 AI Agent 的开源后端：多租户托管与沙箱执行**

以自托管服务形式运行在应用背后的 Agent 后端：每个终端客户获得独立沙箱计算机上的 Agent，按 YAML 定义任务，支持长时间作业、执行前确认与客户间数据隔离。提供 CLI、Go/TypeScript/Python/Java/React/Ink 六种 SDK，兼容既有 Claude Code、Cursor、Codex 插件与 MCP server，资源可部署于本机、Docker Compose、Kubernetes 或其托管云。当前处于 Beta，open source 版单组织，Enterprise 版按年授权支持多组织。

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

- 每个客户一个独立沙箱环境的 Agent，数据相互隔离
- Go/TypeScript/Python/Java/React/Ink 六种 SDK，React 提供 AgentChat 组件
- 复用既有 Claude Code、Cursor、Codex 插件与 MCP servers，沙箱化执行
- Agent 以 YAML 定义，CLI 与 gRPC 接口对接同一后端

## 适用场景

- 在自己开发的 SaaS 产品中为每个客户嵌入可执行任务的 Agent
- 自托管方式运行多租户 Agent 服务并保留数据所有权
- 用现成 IDE/编码插件生态扩展 Agent 的工具能力

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The open-source backend for the agents in your product.** It runs behind
> L52: Your app calls Stigmer, and Stigmer runs the agent on your model provider. Each
> L132: Stigmer runs no model of its own: every edition runs your agents on your own provider key. Stigmer Enterprise is l

## 星数曲线

```mermaid
xychart-beta
    title "stigmer/stigmer 星数(近 15 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 34 --> 160
    line [44, 46, 59, 60, 64, 110, 115, 116, 130, 132, 133, 134, 142, 147, 150]
```

2026-11-29 44 → 2026-12-22 150（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a1cb8479b596` · [字段定义](../../DATASET.md)*
