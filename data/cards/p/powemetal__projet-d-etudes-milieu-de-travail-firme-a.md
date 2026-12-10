# powemetal/projet-d-etudes-milieu-de-travail-firme-a

⭐ 3 · TypeScript · 推送 2026-12-10 · [GitHub](https://github.com/powemetal/projet-d-etudes-milieu-de-travail-firme-a) · [官网](https://studio-pirouette.vercel.app/) · 组织维护

**舞蹈学校在线报名与分期支付系统（学生课程项目）**

加拿大 Maisonneuve 学院课程项目仓库，为客户 Studio Pirouette 开发舞蹈学校的在线报名与支付系统：支持 Stripe 三期分期付款、多子女折扣、家长/教师/管理三种角色，并遵循魁北克 Loi 25 数据合规要求（仅使用虚构数据）。技术栈为 Next.js 16 + TypeScript + Prisma 7 + Neon 托管 PostgreSQL，部署于 Vercel。仓库处于 sprint 0，认证（Clerk）与支付（Stripe）集成尚未完成；README 覆盖环境变量管理、Stripe 本地 webhook 调试与故障排查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Stripe 三期分期付款与 webhook 本地中继调试流程
- 家长/教师/管理三类角色认证规划（Clerk，待集成）
- Zod 校验环境变量，.env 不入库的密钥管理规范
- 含 PR/工单模板与团队协作规则（Loi 25 合规约束）

## 适用场景

- 舞蹈学校等小型机构的在线报名与分期缴费
- 作为软件工程课程项目的协作开发模板
- 学习 Stripe webhook 与 Prisma/Neon 的本地开发调试

## 场景标签

 · 领域:教育/在线报名与支付

## 证据(README 行号)

> L3: > Dépôt du projet de session du cours **420-946-MA — Projet d'étude sur le milieu de travail** (Collège de Maisonneu
> L26: |Application web|Next.js 16 (App Router, TypeScript) + Tailwind CSS 4|
> L28: |Paiements en ligne (versements, rabais multi-enfants)|Stripe : aucun numéro de carte n'est stocké chez nous|

## 星数曲线

```mermaid
xychart-beta
    title "powemetal/projet-d-etudes-milieu-de-travail-firme-a 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `aa827f89ff84` · [字段定义](../../DATASET.md)*
