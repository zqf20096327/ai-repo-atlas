# ahaodev/shadmin

⭐ 179 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ahaodev/shadmin) · [官网](https://shadmin.ahaodev.com) · 个人维护 · 中文 README

**Go + React 的企业级全栈 RBAC 权限管理系统**

基于 Gin、Ent ORM、Casbin 构建后端，前端使用 React、TypeScript、Shadcn UI、TanStack Router 与 Tailwind CSS 的权限管理系统。提供 API 与菜单的细粒度角色权限控制、后端驱动的动态菜单、全局搜索、数据看板、明暗主题等能力，缓存支持 Redis 或 go-cache，默认 SQLite 并支持 PostgreSQL、MySQL。首启自动创建 .env、初始化 SQLite 并填充种子数据，默认账号 admin/admin123，另提供 Swagger 文档与面向 AI agent 的 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Casbin 的 API 与菜单细粒度 RBAC 权限控制
- 多数据库开箱支持：SQLite（默认）、PostgreSQL、MySQL
- 后端驱动的动态菜单树与权限感知渲染
- 提供面向 AI agent 的 CLI

## 适用场景

- 搭建需要角色权限管理的后台管理系统
- 作为 Go + React 全栈项目的工程脚手架
- 让 AI agent 通过 CLI 操作管理系统

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **An Enterprise-Grade Full-Stack RBAC Permission Management System Built with Go + React**
> L18: - 🏗️ **Clean Architecture** — Domain‑driven layered design (Controller → Usecase → Repository)
> L58: - CLI for AI agents

## 星数曲线

```mermaid
xychart-beta
    title "ahaodev/shadmin 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-22", "2026-11-27", "2026-12-05", "2026-12-07"]
    y-axis "stars" 173 --> 180
    line [174, 175, 176, 177, 178, 179, 179]
```

2026-11-07 174 → 2026-12-07 179（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `e5d2b7b56b27` · [字段定义](../../DATASET.md)*
