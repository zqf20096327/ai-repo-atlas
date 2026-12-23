# IBM/mcp-context-forge

⭐ 5,059 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/IBM/mcp-context-forge) · [官网](https://ibm.github.io/mcp-context-forge/) · 组织维护

**面向 AI 团队的 MCP/A2A/REST 网关与注册中心**

IBM 开源的注册中心与代理，将 MCP 服务器、A2A 服务与 REST/gRPC API 联合为统一端点，提供集中治理、发现与可观测性。功能涵盖工具/Agent/API 三类网关、40+ 插件扩展、REST-to-MCP 与 gRPC-to-MCP 适配、认证/限流/重试、OpenTelemetry 追踪（Phoenix/Jaeger/Zipkin 等）与 Redis 联合缓存。要求 Python ≥ 3.11，启动前必须配置 JWT_SECRET_KEY 与 AUTH_ENCRYPTION_SECRET；可经 PyPI、Docker/Podman、Helm 部署，支持 Kubernetes 多集群，arm64 生产环境暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一网关联合 MCP、A2A 与 REST/gRPC API
- REST/gRPC 服务虚拟化为 MCP 兼容工具与服务器
- OpenTelemetry 可观测性，含 token 用量与成本指标
- PyPI/Docker/Podman/Helm 多途径部署，支持 Kubernetes 多集群

## 适用场景

- 为多个 MCP 服务器提供统一接入端点与治理
- 将既有 REST/gRPC 服务包装为 MCP 工具
- 对企业 AI 工具调用做限流、认证与追踪
- 用 Admin UI 管理工具注册与日志监控

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: **ContextForge** is an open source registry and proxy that federates tools, agents, and APIs into one clean endpoin
> L19: - **Tools Gateway** — MCP, REST, gRPC-to-MCP translation, and TOON compression
> L25: It runs as a fully compliant MCP server, deployable via PyPI or Docker, and scales to multi-cluster environments on

## 星数曲线

```mermaid
xychart-beta
    title "IBM/mcp-context-forge 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4857 --> 5077
    line [4875, 4877, 4888, 4893, 4898, 4904, 4911, 4919, 4935, 4942, 4948, 4949, 4950, 4966, 4977, 4987, 4988, 4992, 4996, 5006, 5010, 5026, 5035, 5038, 5044, 5052, 5059]
```

2026-11-24 4,875 → 2026-12-23 5,059（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d403138a5ffb` · [字段定义](../../DATASET.md)*
