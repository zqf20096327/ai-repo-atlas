# Hazrat-Ali9/Expense-Tracker-API

⭐ 75 · Python · 推送 2026-12-30 · [GitHub](https://github.com/Hazrat-Ali9/Expense-Tracker-API) · [官网](https://github.com/Hazrat-Ali9/Expense-Tracker-API) · 个人维护

**个人收支记账的 RESTful 后端：注册、JWT 鉴权与交易 CRUD**

以 FastAPI 构建的个人收支记录后端服务，配合 SQLAlchemy、PostgreSQL 与 Pydantic，提供用户注册（Argon2 哈希）、OAuth2 登录与过期 JWT 访问令牌，以及收入/支出事务的增删改查与按类型、类别、金额区间过滤。所有事务查询限定在已认证用户范围内，防止跨用户访问。运行方式包括 Docker Compose（同时启动 API 与 PostgreSQL）与本地 Python 环境，附带 6 个 pytest 用例、`/docs` OpenAPI 文档及 render.yaml 一键部署到 Render。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JWT/OAuth2 鉴权，事务查询按认证用户隔离
- 交易 CRUD 与 type/category/金额区间过滤端点
- Docker Compose 一键启动 API 与 PostgreSQL
- render.yaml 支持 Render Blueprint 部署

## 适用场景

- 为个人记账应用搭建后端 API
- 学习 FastAPI + SQLAlchemy + JWT 的完整认证实现
- 快速部署一个带数据库的 REST 服务到 Render

## 场景标签

 · 领域:个人财务/后端开发

## 证据(README 行号)

> L3: A production-ready personal expense tracker built with FastAPI, SQLAlchemy,
> L11: - OAuth2-compatible login with expiring JWT access tokens
> L44: docker compose up --build

## 星数曲线

```mermaid
xychart-beta
    title "Hazrat-Ali9/Expense-Tracker-API 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 47 --> 77
    line [49, 51, 57, 58, 60, 61, 62, 63, 64, 65, 66, 70, 71, 72, 75, 75]
```

2026-12-03 49 → 2027-01-01 75（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `0559e28da48b` · [字段定义](../../DATASET.md)*
