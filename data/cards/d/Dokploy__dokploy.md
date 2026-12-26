# Dokploy/dokploy

⭐ 39,207 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Dokploy/dokploy) · [官网](https://dokploy.com/) · 组织维护

**面向团队与 AI agent 的自托管 PaaS，部署应用与数据库**

开源自托管的平台即服务（PaaS），用于部署和管理应用、数据库与服务器。支持通过 Nixpacks/Buildpacks/Dockerfile 部署多语言应用，管理 PostgreSQL、MySQL、MariaDB、MongoDB、Redis 等数据库，提供预览部署、一键回滚、数据库备份、Docker Compose/Swarm、Traefik 域名路由与 HTTPS、实时监控与日志上报等功能。内置 AI 助手可根据描述生成部署配置并分析日志（用户自带 AI provider），并通过官方 MCP server 将 Dokploy API 暴露为工具供 agent 调用。企业版功能含 SSO、SCIM、审计日志等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.7 天,年发版 49,384 位贡献者
- 涨星:近 1 天 **+31**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 792,855(100 个 release)

## 能力要点

- 多来源部署：Git 仓库、Docker 镜像或拖拽上传，push 自动部署
- 数据库管理与 S3 兼容备份调度，支持加密与恢复
- AI 助手生成部署配置、分析日志，官方 MCP server 供 agent 操作基础设施
- CLI/REST API/TypeScript SDK 管理，支持 headless 模式仅提供 API

## 适用场景

- 在自有 VPS 上部署和管理团队的应用与数据库
- 为每个 PR 生成隔离的预览部署环境
- 让 Claude/Cursor 等 agent 通过 MCP 工具部署和运维基础设施
- 跨多节点扩展应用并实现高可用

## 场景标签

 · 领域:开发运维/部署平台

## 证据(README 行号)

> L10: Dokploy is a free, self-hostable Platform as a Service (PaaS) that simplifies the deployment and management of appl
> L39: - **Built for AI Agents**: Let agents like Claude, Cursor, or Codex deploy and operate your infrastructure through 

## 星数曲线

```mermaid
xychart-beta
    title "Dokploy/dokploy 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 38684 --> 39254
    line [38731, 38745, 38765, 38783, 38803, 38840, 38870, 38894, 38915, 38925, 38948, 38991, 39024, 39037, 39048, 39054, 39077, 39095, 39117, 39125, 39130, 39145, 39156, 39165, 39175, 39188, 39207]
```

2026-11-27 38,731 → 2026-12-26 39,207（+476）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `379f42a610e2` · [字段定义](../../DATASET.md)*
