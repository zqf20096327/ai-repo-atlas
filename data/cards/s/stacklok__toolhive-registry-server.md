# stacklok/toolhive-registry-server

⭐ 31 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/stacklok/toolhive-registry-server) · [官网](https://docs.stacklok.com/toolhive/guides-registry/) · 组织维护

**企业级 MCP 服务器/技能目录注册与访问治理服务**

面向组织内部的 MCP 基础设施治理层：将来自 Git 仓库、Kubernetes 集群、上游注册表、本地文件和 Admin API 的 MCP 服务器、技能与插件条目聚合为命名目录，供团队和 AI 客户端查询。每个目录可按 JWT claim 设置条目可见性，支持 OAuth 2.0/OIDC 接入现有身份提供方，输出符合 NIST SP 800-53 AU-3 的审计日志。实现官方 MCP Registry API 规范，数据存于 PostgreSQL，配置走 YAML 文件，可独立部署或作为 ToolHive 平台组件运行。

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

- 实现官方 MCP Registry API 规范，兼容规范客户端
- 五种来源类型聚合，来源与注册表多对多组合
- 基于 JWT claim 的多租户条目可见性与分角色管理
- SIEM 兼容审计日志与 Kubernetes CRD 自动发现同步

## 适用场景

- 为组织内的 AI 客户端提供统一的 MCP 服务器发现入口
- 按团队区分目录可见范围并留存访问审计记录
- 从内部 Git 仓库和 K8s 集群自动同步 MCP 条目

## 场景标签

 · 领域:AI 基础设施/MCP 治理

## 证据(README 行号)

> L12: The ToolHive Registry Server aggregates MCP servers, skills, and plugins from Git repos, Kubernetes clusters, upstr
> L14: It implements the official Model Context Protocol (MCP) Registry API specification. If you're not familiar with MCP
> L16: **Why ToolHive Registry Server?** Most MCP setups start with a flat list of servers and no access control. As adopt

## 星数曲线

```mermaid
xychart-beta
    title "stacklok/toolhive-registry-server 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-09"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 31, 31]
```

2026-11-10 29 → 2026-12-09 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ec00766de51a` · [字段定义](../../DATASET.md)*
