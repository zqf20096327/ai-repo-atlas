# yile2020/fastapi-react-admin

⭐ 246 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yile2020/fastapi-react-admin) · [官网](https://fra.qihanglabs.com) · 个人维护 · 中文 README

**FastAPI+React 单仓管理后台基座：权限、审批、MCP 接入开箱即用**

以 pnpm + turbo 单仓组织的管理后台基座：后端 FastAPI + Celery，前端 React 19 + shadcn/ui，同仓含 web 控制台、Electron 桌面模板与 Expo 移动模板。核心机制包括行级数据权限、飞书式审批流设计器、通过短期委托 JWT 与写操作预览确认的 MCP 接入、S3 分片续传上传，以及 OpenAPI 生成的类型契约。数据库可在 PostgreSQL / SQL Server / MySQL 三者间切换。AI 相关能力有 MCP 工具暴露、审批中的 AI 预审与表单填写，兼容任意 OpenAI 兼容 API。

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

- 行级数据权限：同一张表按数据范围限制可见行
- MCP 接入以登录用户身份调用工具，写操作需网页确认并留审计
- 单仓覆盖 web / Electron 桌面 / Expo 移动端，一条命令启动前后端
- 数据库三选一（PostgreSQL / SQL Server / MySQL），同一套代码

## 适用场景

- 新管理系统的权限与审批底座，直接写业务逻辑
- 让外部 agent 以受权限约束的方式调用后台能力
- 需要桌面端（打印/本地硬件）与移动端审批的内部系统

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **A batteries-included admin foundation · FastAPI + React 19 + shadcn/ui**
> L71: - **MCP access that can't overreach** — an external agent hub (Yuxi, LibreChat, Claude Desktop…) calls tools as the
> L100: |**MCP access**|expose capabilities to an external agent hub over MCP · delegation JWT acting as the signed-in use

## 星数曲线

```mermaid
xychart-beta
    title "yile2020/fastapi-react-admin 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 243 --> 268
    line [262, 263, 264, 263, 265, 266, 252, 253, 255, 245, 246, 247, 246, 246]
```

2026-11-27 262 → 2026-12-26 246（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2d7af15329e1` · [字段定义](../../DATASET.md)*
