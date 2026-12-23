# stacklok/toolhive-registry-server

⭐ 31 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/stacklok/toolhive-registry-server) · [官网](https://docs.stacklok.com/toolhive/guides-registry/) · 组织维护

**企业级 MCP 服务器/技能/插件注册与治理层**

提供 MCP 注册服务：从 Git 仓库、Kubernetes 集群、上游注册表、本地文件和 Admin API 五类来源聚合 MCP 服务器、技能与插件条目，组成命名目录供团队与 AI 客户端查询。实现官方 MCP Registry API 规范，支持 JWT claim 的多租户可见性控制、OAuth 2.0/OIDC 接入既有身份提供方、基于角色的管理，以及符合 NIST SP 800-53 AU-3 的审计日志。以 Go 编写，使用 PostgreSQL 后端，需 --config 指定 YAML 配置文件。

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

- 实现官方 MCP Registry API 规范，兼容规范的客户端开箱即用
- 五类来源聚合（API/Git/File/Managed/Kubernetes），多对多组合成不同可见性的目录
- JWT claim 可见性控制与 OAuth 2.0/OIDC 身份提供方接入
- Kubernetes CRD 自动发现同步，支持多副本分租同步

## 适用场景

- 为组织内 MCP 服务器建立带访问控制的统一目录
- 同一内部目录按团队暴露不同可见范围的条目
- 记录谁在何时访问了哪些 MCP 条目以满足审计要求

## 场景标签

 · 领域:MCP 基础设施/治理

## 证据(README 行号)

> L12: The ToolHive Registry Server aggregates MCP servers, skills, and plugins from Git repos, Kubernetes clusters, upstr
> L14: It implements the official Model Context Protocol (MCP) Registry API specification. If you're not familiar with MCP

## 星数曲线

```mermaid
xychart-beta
    title "stacklok/toolhive-registry-server 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-23"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 31, 31]
```

2026-11-24 29 → 2026-12-23 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4752f3d163d8` · [字段定义](../../DATASET.md)*
