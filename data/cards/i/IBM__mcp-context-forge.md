# IBM/mcp-context-forge

⭐ 4,977 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/IBM/mcp-context-forge) · [官网](https://ibm.github.io/mcp-context-forge/) · 组织维护

**面向 AI 团队的 MCP/A2A/REST 网关与注册代理**

IBM 开源的 AI 网关、注册表与代理，将任意 MCP 服务器、A2A 服务或 REST/gRPC API 聚合为统一端点，提供集中式发现、治理与可观测性。提供工具网关（含 gRPC-to-MCP 翻译）、Agent 网关（A2A、OpenAI/Anthropic 兼容路由）、限流/认证/重试、40+ 插件扩展、OpenTelemetry 追踪（Phoenix/Jaeger/Zipkin 等后端）、Admin UI 与 Web UI。支持 Redis 联邦缓存与 Kubernetes 多集群部署。需配置 JWT_SECRET_KEY 与 AUTH_ENCRYPTION_SECRET 方可启动；arm64 生产环境暂不支持容器镜像。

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

- 聚合 MCP、A2A、REST/gRPC API 为统一端点，支持联邦与发现
- 40+ 插件扩展传输与协议，TOON 压缩与 gRPC-to-MCP 翻译
- OpenTelemetry 可观测性及 LLM token 用量/成本指标
- PyPI/Docker/Podman/Helm 多种部署方式，Redis 联邦缓存

## 适用场景

- 为企业内多台 MCP 服务器与遗留 REST API 提供统一治理入口
- 管理 Agent 与工具调用，接入 OpenAI/Anthropic 兼容路由
- 搭建多集群网关并通过 OpenTelemetry 统一追踪 LLM 调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: **ContextForge** is an open source registry and proxy that federates tools, agents, and APIs into one clean endpoin
> L43: **ContextForge** is an open source registry and proxy that federates any Model Context Protocol (MCP) server, A2A s
> L25: It runs as a fully compliant MCP server, deployable via PyPI or Docker, and scales to multi-cluster environments on

## 星数曲线

```mermaid
xychart-beta
    title "IBM/mcp-context-forge 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4797 --> 4993
    line [4813, 4814, 4820, 4825, 4833, 4841, 4852, 4862, 4868, 4872, 4875, 4877, 4888, 4893, 4898, 4904, 4911, 4919, 4935, 4942, 4948, 4949, 4950, 4966, 4977, 4977]
```

2026-11-12 4,813 → 2026-12-11 4,977（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `56f59266889e` · [字段定义](../../DATASET.md)*
