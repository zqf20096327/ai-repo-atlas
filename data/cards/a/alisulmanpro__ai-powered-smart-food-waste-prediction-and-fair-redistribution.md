# alisulmanpro/ai-powered-smart-food-waste-prediction-and-fair-redistribution

⭐ 3 · HTML · 推送 2026-12-08 · [GitHub](https://github.com/alisulmanpro/ai-powered-smart-food-waste-prediction-and-fair-redistribution) · 个人维护

**预测剩余食物并向慈善机构公平分配的决策支持系统**

毕业设计 monorepo，包含三部分：FastAPI + SQLAlchemy + PostgreSQL 后端、React 管理面板、React Native (Expo) 移动端（捐赠者/接收者）。目标功能为剩余食物预测、接收机构过滤与公平排序、收集路线规划；当前已实现数据库 schema、JWT 认证与角色管理，预测、分配与路线规划尚在后续计划中（L117）。预测结果仅作估计，需人工监督（L3）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- FastAPI + PostgreSQL 后端，Docker Compose 一键启动并自动迁移与种子数据
- JWT/OAuth2 认证、argon2 密码哈希、服务端角色检查与审计日志
- React 19 管理面板与 React Native (Expo) 移动端三端一体
- 技术栈含 scikit-learn 与 OR-Tools，用于预测与规划

## 适用场景

- 管理剩余食物捐赠并按公平权重排序接收机构
- 为食物银行类组织搭建捐赠与接收方管理平台
- 作为全栈 + 机器学习毕业设计参考项目

## 场景标签

 · 领域:公益/供应链决策支持

## 证据(README 行号)

> L7: |Backend API|`backend/`|FastAPI, SQLAlchemy 2, Alembic, PostgreSQL, scikit-learn, OR-Tools|
> L117: Next steps (see `docs/implementation.md`): donations, historical data + prediction, eligibility and allocation, co

## 星数曲线

```mermaid
xychart-beta
    title "alisulmanpro/ai-powered-smart-food-waste-prediction-and-fair-redistribution 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `206b5cdaed73` · [字段定义](../../DATASET.md)*
