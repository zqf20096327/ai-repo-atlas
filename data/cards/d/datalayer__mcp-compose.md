# datalayer/mcp-compose

⭐ 13 · Python · BSD-3-Clause · 推送 2026-12-28 · [GitHub](https://github.com/datalayer/mcp-compose) · [官网](https://mcp-compose.datalayer.tech) · 组织维护

**统一编排管理多个 MCP 服务器，提供 REST API 与 Web UI**

类 Docker Compose 的 MCP 服务器编排工具：从单一界面启动、停止、监控多个 MCP 服务器，自动发现并组合工具与提示，支持命名冲突的前缀/后缀/覆盖策略；在 STDIO 与 SSE/HTTP/Streamable HTTP 协议间做透明转换。提供 32 个端点的 REST API、Python API、React Web UI（服务器管理、工具调用、日志流、指标图表），支持 Token 认证、限流与 Prometheus 指标导出，可经 PyPI 安装或以 docker-compose 部署。面向需要统一管理 MCP 基础设施的开发者与团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 MCP 服务器生命周期管理与自动重启、配置热加载
- STDIO ↔ SSE/HTTP/Streamable HTTP 协议转换桥接
- 32 端点 REST API + Python API + 8 页面 React Web UI
- Token 认证、限流与 Prometheus/WebSocket 监控

## 适用场景

- 本地开发时一条命令拉起多个 MCP 服务器并实时查看状态
- 把多个 MCP 服务器的工具聚合为统一接口供 AI Agent 调用
- 让 STDIO 方式运行的旧 MCP 服务器经 SSE 暴露给客户端
- 团队内以 Docker 与共享控制面标准化 MCP 服务器运维

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **Similar to Docker Compose - Orchestrate Model Context Protocol (MCP) servers with management capabilities, REST
> L18: MCP Compose is a comprehensive solution for managing multiple MCP servers in a unified environment. It provides aut
> L93: - Agent tool ecosystems: Compose and expose tools from multiple MCP servers into a single, unified interface for AI

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/mcp-compose 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e2f1ded8dff2` · [字段定义](../../DATASET.md)*
