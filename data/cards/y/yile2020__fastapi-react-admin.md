# yile2020/fastapi-react-admin

⭐ 263 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yile2020/fastapi-react-admin) · [官网](https://fra.wubunan.com) · 个人维护 · 中文 README

**给开发者的 AI 友好型全栈后台管理系统基座**

FastAPI + React 19 的 monorepo 管理后台基础工程，包含后端、web 控制台、Electron 桌面模板与 Expo 移动模板。核心机制：RBAC 加行级数据权限、Feishu 风格审批工作流、权限绑定的 AI 助手（写操作预览确认并审计、经 MCP 网关暴露工具）、S3 断点续传、PostgreSQL/SQL Server/MySQL 三库切换。为 AI 协作开发设计：50+ 目录级 CLAUDE.md/AGENTS.md 规则文件、OpenAPI 生成类型契约、1600+ 真实依赖测试。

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

- 行级数据权限：角色决定用户能看到哪些行
- AI 助手权限与数据范围绑定，写操作预览确认并全程审计，附 MCP 网关
- pnpm+turbo monorepo 覆盖 web/桌面/移动，一个 pnpm dev 启动前后端
- 1,600+ 针对真实数据库与浏览器的测试，E2E 报告公开

## 适用场景

- 新管理系统项目跳过登录、权限、审批等通用模块，直接写业务逻辑
- 需要按部门隔离数据可见范围的后台系统
- 给已有后台接入权限受控的 AI 助手
- 一套代码同时交付 web 管理台与桌面端

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L9: Row-level permissions · multi-tab that keeps state · approval workflow · an AI assistant that can't overreach · S3 s
> L71: - **An AI assistant that can't overreach** — it can do exactly what the signed-in user can do; write actions are pr
> L41: The backend, the web admin console, a desktop template, a mobile template and the docs site live in one pnpm + turb

## 星数曲线

```mermaid
xychart-beta
    title "yile2020/fastapi-react-admin 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 234 --> 266
    line [236, 237, 257, 262, 263, 264, 263, 263]
```

2026-11-20 236 → 2026-12-05 263（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7c4b420573a2` · [字段定义](../../DATASET.md)*
