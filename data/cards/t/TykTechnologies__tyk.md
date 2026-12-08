# TykTechnologies/tyk

⭐ 10,910 · Go · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/TykTechnologies/tyk) · [官网](https://tyk.io/docs/getting-started/quick-start) · 组织维护

**面向企业与云原生场景的 API 与 AI 网关，支持 MCP**

用 Go 编写的开源 API 与 AI 网关，支持 REST、GraphQL、TCP、gRPC 与 MCP 协议。核心机制包括限流配额、多种认证（JWT/Bearer/Basic/客户端证书）、分析日志、热重载与插件架构（Python/JavaScript/Go/gRPC）。MCP 网关可解析 JSON-RPC 2.0 并按工具、资源、提示应用策略，还可从 REST API 直接生成 MCP 代理。提供 Docker、Helm、Ansible、系统包及源码编译等安装方式；Dashboard 与 Operator 等企业组件需许可，ee 目录代码为商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 网关：对 AI agent 流量做认证、限流与按工具的访问控制
- 支持从 REST API 直接生成 MCP 代理，无需单独托管 MCP 服务器
- 多协议支持：REST（原生 OpenAPI）、SOAP、GraphQL、gRPC、TCP、MCP
- 插件架构支持 Python/JavaScript/Go 及任何 gRPC 语言

## 适用场景

- 为 AI agent 访问 MCP 服务器提供认证、限流与审计
- 为微服务 API 统一管理认证、限流与版本控制
- 导入 OpenAPI/Swagger 文档快速搭建 API 网关
- 对 LLM 流量做模型路由与预算管控（搭配 Tyk AI Studio）

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Tyk Gateway** is the cloud-native, open source, enterprise-ready API and AI Gateway supporting REST, GraphQL, TCP
> L116: MCP Gateway: Put the gateway in front of remote Model Context Protocol servers so AI agent traffic is authenticate
> L85: Tyk Gateway governs MCP traffic from AI agents, applying authentication, rate limiting and per-tool access control 

## 星数曲线

```mermaid
xychart-beta
    title "TykTechnologies/tyk 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 10876 --> 10915
    line [10879, 10880, 10881, 10883, 10885, 10886, 10888, 10890, 10895, 10896, 10898, 10897, 10901, 10902, 10904, 10907, 10912, 10911, 10910, 10909, 10909]
```

2026-11-08 10,879 → 2026-12-08 10,909（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `fca94f4398ea` · [字段定义](../../DATASET.md)*
