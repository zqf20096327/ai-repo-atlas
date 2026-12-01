# zoonk/zoonk

⭐ 159 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/zoonk/zoonk) · [官网](https://zoonk.com) · 组织维护

**面向学习者的 AI 应用：把目标转为每日学习计划**

Zoonk 是一个 Web 应用仓库：用户用自己的话描述学习目标，应用据此生成每日学习计划，包含课程、练习与复习，按目标日期排布。技术栈为 Next.js monorepo（pnpm 管理），使用 PostgreSQL/Prisma 做数据层，better-auth 做登录，课程与计划等生成内容通过 Vercel AI Gateway 调用模型，未配置网关时可用自己的 AI_GATEWAY_API_KEY。运行需本机 Node.js v26、pnpm v12 与 PostgreSQL v18，无需环境变量即可本地启动，登录验证码落在本地邮箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按用户目标生成每日学习计划，含课程、练习与复习
- 生成内容经由 Vercel AI Gateway，可接入自有 AI_GATEWAY_API_KEY
- 无必填环境变量：本地默认配置，未配置的服务保持关闭
- 支持 Portless 本地多应用开发与 LAN HTTPS 真机测试流程

## 适用场景

- 为某个有截止日期的学习目标生成每日学习安排
- 自托管一个 AI 驱动的学习计划应用
- 在手机等设备上通过 LAN 测试学习应用

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L3:  Tell us your goal in your own words. Zoonk plans every day until your date, with lessons, practice and reviews shap
> L25: No environment variable is required: the apps use local defaults, sign-in codes land in the local mailbox, and serv

## 星数曲线

```mermaid
xychart-beta
    title "zoonk/zoonk 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-26", "2026-11-27", "2026-12-01"]
    y-axis "stars" 155 --> 160
    line [158, 156, 158, 157, 156, 157, 158, 159, 159]
```

2026-10-29 158 → 2026-12-01 159（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `92efa63fd4da` · [字段定义](../../DATASET.md)*
