# giantswarm/muster

⭐ 45 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/giantswarm/muster) · [官网](https://giantswarm.github.io/muster/) · 组织维护

**MCP 聚合网关：为组织提供一个端点接入所有 MCP 服务器**

muster 是一个聚合型 Model Context Protocol 服务器，把组织内运行的多个 MCP 服务器（MES、服务台、CRM、Kubernetes、Prometheus 等）的工具汇总到单一经过认证的 MCP 端点。AI agent 通过 13 个元工具（list_tools/filter_tools/describe_tool/call_tool 及资源与提示对应物）做分页发现与调用，按请求头声明的工具集限定可用面，以用户身份转发调用。支持 OAuth 2.1 + Dex SSO、Kubernetes 自定义资源（MCPServer/Workflow）、多步工作流、OpenTelemetry/Prometheus 可观测性。单二进制可本地运行，也可经 Helm 部署为集群服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个元工具做分页/相关性排序的工具发现，降低上下文占用
- OAuth 2.1 资源服务器 + Dex SSO，按用户身份转发下游调用
- MCPServer/Workflow Kubernetes 自定义资源与 Helm chart（含 RBAC、网络策略、监控面板）
- 确定性多步工作流工具，支持 forEach/parallel、运行存储与恢复

## 适用场景

- 为组织的多个 MCP 服务器提供统一认证端点，agent 连接一次即可用全部工具
- 在 IDE（Cursor、VS Code、Claude Code）中通过一个入口访问本地与远程 MCP 服务器
- 把多步骤运维流程封装为可重试、可恢复的确定性工具
- 以 Kubernetes 原生方式集中管理平台工具面并做审计与观测

## 场景标签

`模型网关` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: muster is an aggregating Model Context Protocol server.
> L17: serves all of their tools through a single MCP endpoint. AI agents
> L33: - **Discovery that fits a context window.** Clients see thirteen meta-tools: `list_tools`,

## 星数曲线

```mermaid
xychart-beta
    title "giantswarm/muster 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-18"]
    y-axis "stars" 39 --> 46
    line [40, 41, 42, 43, 44, 45, 45]
```

2026-11-19 40 → 2026-12-18 45（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c0ddb15750c4` · [字段定义](../../DATASET.md)*
