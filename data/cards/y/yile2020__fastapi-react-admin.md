# yile2020/fastapi-react-admin

⭐ 265 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/yile2020/fastapi-react-admin) · [官网](https://fra.wubunan.com) · 个人维护 · 中文 README

**给开发者的 AI 友好后台管理基座：权限/审批/助手一体**

基于 FastAPI + React 19 + shadcn/ui 的 monorepo 管理后台基座，覆盖登录、RBAC、行级数据权限、审批流（飞书式表单设计器）、文件上传、通知、定时任务与开放 API。AI 相关能力有两类：内置 AI 助手基于 pydantic-ai，工具调用受当前用户权限与数据范围约束、写操作需预览确认并留审计，外部系统可经 MCP 网关访问；仓库结构面向 AI 编码（50+ 目录级规则文件、OpenAPI 生成的类型契约、1600+ 真实依赖测试）。桌面端为 Electron，移动端为 Expo。要求 Node ≥22.13、Python ≥3.11、uv 与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行级数据权限：同表按角色限定可见数据行
- AI 助手权限绑定、写操作预览确认、调用审计，外接 MCP 网关
- pnpm + turbo 单仓包含 web/桌面/移动/文档，pnpm arch:check 在 CI 强制分层
- 1600+ 测试针对真实数据库与浏览器运行，无 mock

## 适用场景

- 为新业务系统快速搭起带权限与审批的后台
- 让 AI 编码助手在单仓内同时改后端与前端
- 需要桌面端（静默打印/自动更新）与移动端审批的管理系统

## 场景标签

 · 领域:后台管理系统/开发脚手架

## 证据(README 行号)

> L9: Row-level permissions · multi-tab that keeps state · approval workflow · an AI assistant that can't overreach · S3 s
> L71: - **An AI assistant that can't overreach** — it can do exactly what the signed-in user can do; write actions are pr
> L100: |**AI assistant**|full-page chat + side drawer · tool calls bound by permissions and data scopes · preview + confi

## 星数曲线

```mermaid
xychart-beta
    title "yile2020/fastapi-react-admin 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-11"]
    y-axis "stars" 234 --> 267
    line [236, 237, 257, 262, 263, 264, 263, 265, 265]
```

2026-11-20 236 → 2026-12-11 265（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `7423989b7add` · [字段定义](../../DATASET.md)*
