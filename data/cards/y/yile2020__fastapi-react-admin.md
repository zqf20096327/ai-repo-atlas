# yile2020/fastapi-react-admin

⭐ 246 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yile2020/fastapi-react-admin) · [官网](https://fra.qihanglabs.com) · 组织维护 · 中文 README

**AI 协作友好的 FastAPI+React 中后台管理基础框架**

以 pnpm+turbo monorepo 组织的后台管理系统基础工程：后端 FastAPI+Celery，前端 React 19+shadcn/ui，单仓库覆盖 web 管理台、Electron 桌面模板与 Expo 移动端模板。内置 RBAC 与行级数据权限、类飞书审批流设计器、MCP 工具接入（委托 JWT 限定为登录用户权限、写操作需网页确认）、S3 兼容文件上传、OpenAPI 生成的前后端类型契约，以及 50+ 个面向 AI 编码助手的 CLAUDE.md/AGENTS.md 规则文件。支持 PostgreSQL/SQL Server/MySQL 三种数据库切换。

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

- 行级数据权限：角色决定可见的数据行，规则配置错误时 UI 提示
- MCP 接入：外部 agent hub 以委托 JWT 按登录用户权限调用，写操作预览+网页确认+审计
- React 19 <Activity> 多标签页保留 DOM 与状态
- 50+ 个 per-directory CLAUDE.md/AGENTS.md 规则文件供 AI 编码助手读取

## 适用场景

- 作为新管理系统的起点，直接写业务逻辑而跳过登录/权限/审批等基建
- 让外部 AI agent 以受限权限安全地调用后台系统能力
- 审批流中用 AI 做预审与表单填写
- 一套代码同时产出 web、桌面与移动端客户端

## 场景标签

 · 领域:企业应用/中后台管理系统

## 证据(README 行号)

> L7: **A batteries-included admin foundation · FastAPI + React 19 + shadcn/ui**
> L71: - **MCP access that can't overreach** — an external agent hub (Yuxi, LibreChat, Claude Desktop…) calls tools as the
> L113: |**Backend**|FastAPI · Pydantic 2 · SQLAlchemy 2 (async) · Alembic · Redis · Celery · Socket.IO · Apache OpenDAL ·

## 星数曲线

```mermaid
xychart-beta
    title "yile2020/fastapi-react-admin 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28"]
    y-axis "stars" 243 --> 268
    line [262, 263, 264, 263, 265, 266, 252, 253, 255, 245, 246, 247, 246, 246]
```

2026-11-29 262 → 2026-12-28 246（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `eb721898c3f6` · [字段定义](../../DATASET.md)*
