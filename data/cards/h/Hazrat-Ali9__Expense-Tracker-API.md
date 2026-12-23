# Hazrat-Ali9/Expense-Tracker-API

⭐ 66 · Python · 推送 2026-12-21 · [GitHub](https://github.com/Hazrat-Ali9/Expense-Tracker-API) · [官网](https://github.com/Hazrat-Ali9/Expense-Tracker-API) · 个人维护

**个人收支记账 REST API 后端（FastAPI + PostgreSQL）**

基于 FastAPI、SQLAlchemy、PostgreSQL、Pydantic 与 JWT 认证的个人收支交易管理后端。提供用户注册（Argon2 哈希）、OAuth2 登录签发访问令牌，以及收支交易的增删改查；所有交易查询限定在已认证用户自身数据范围内。支持按类型、类别、金额区间过滤，内置 OpenAPI 交互文档与 6 个 pytest 用例，提供 Docker Compose 开发环境和 Render Blueprint 部署配置。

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

- JWT 认证下每条交易查询限定为当前用户数据
- 按类型/类别/最小/最大金额过滤交易
- Docker Compose 一键启动 API 与 PostgreSQL
- render.yaml 支持 Render Blueprint 部署

## 适用场景

- 为自己的收支流水搭建自托管后端
- 作为学习 FastAPI 认证与 CRUD 的示例项目
- 需要多用户隔离的个人记账 API

## 场景标签

 · 领域:个人财务/后端开发

## 证据(README 行号)

> L3: A production-ready personal expense tracker built with FastAPI, SQLAlchemy,
> L4: PostgreSQL, Pydantic, and JWT authentication. Every transaction query is scoped

## 星数曲线

```mermaid
xychart-beta
    title "Hazrat-Ali9/Expense-Tracker-API 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 21 --> 70
    line [25, 26, 30, 31, 32, 33, 34, 49, 51, 57, 58, 60, 61, 62, 63, 64, 65, 66, 66]
```

2026-11-24 25 → 2026-12-23 66（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `7d041d4cffc5` · [字段定义](../../DATASET.md)*
