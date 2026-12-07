# Dokploy/dokploy

⭐ 38,925 · TypeScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/Dokploy/dokploy) · [官网](https://dokploy.com/) · 组织维护

**自托管 PaaS：为团队与 AI Agent 部署应用、数据库和服务器**

免费自托管的平台即服务（PaaS），覆盖应用部署（Nixpacks/Buildpacks/Dockerfile/静态站）、Git 仓库自动部署、PR 预览部署、一键回滚、多数据库管理、备份到 S3、Docker Compose/Swarm 支持、Traefik 域名路由与 HTTPS、多服务器与多节点高可用、实时监控与日志外发。AI 相关功能包括：描述需求生成可部署配置的 AI 助手（可接入自有 AI provider），以及官方 MCP 服务器将 Dokploy API 暴露为工具供 Claude/Cursor/Codex 等 Agent 操作基础设施。安装为一条 VPS 脚本命令，另有托管云版本；SSO/SCIM/白标等属企业版功能。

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

- 自托管部署 Node.js/PHP/Python/Go 等应用与 PostgreSQL/MySQL/MongoDB 等数据库
- 官方 MCP 服务器将 API 暴露为工具，供 AI Agent 部署与运维基础设施
- CLI/REST API/OpenAPI/TypeScript SDK 多方式管理，支持 headless 模式
- AI 助手根据描述生成部署配置并分析日志，可接入自有 AI provider

## 适用场景

- 在自有 VPS 上托管网站、后端与数据库并自动部署
- 让 Claude/Cursor 等 Agent 通过 MCP 工具代为运维部署平台
- 按 PR 生成隔离预览环境并一键回滚
- 多服务器/多节点场景下扩容与管理高可用应用

## 场景标签

 · 领域:开发运维基础设施

## 证据(README 行号)

> L10: Dokploy is a free, self-hostable Platform as a Service (PaaS) that simplifies the deployment and management of appl
> L24: - **AI Assistant**: Describe what you want to run and get a ready-to-deploy setup, or let AI analyze your logs, usi
> L39: - **Built for AI Agents**: Let agents like Claude, Cursor, or Codex deploy and operate your infrastructure through 

## 星数曲线

```mermaid
xychart-beta
    title "Dokploy/dokploy 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 37907 --> 39017
    line [37999, 38300, 38395, 38418, 38450, 38484, 38505, 38531, 38555, 38571, 38596, 38617, 38625, 38636, 38644, 38662, 38712, 38731, 38745, 38765, 38783, 38803, 38840, 38870, 38894, 38915, 38925]
```

2026-11-07 37,999 → 2026-12-07 38,925（+926）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `137e7e158376` · [字段定义](../../DATASET.md)*
