# zoonk/zoonk

⭐ 161 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zoonk/zoonk) · [官网](https://zoonk.com) · 组织维护

**把学习目标变成每日学习计划的 AI 应用**

Zoonk 是一个学习类 Web 应用：用户用自己的话描述目标，应用据此生成到目标日期为止的每日学习计划，包含课程、练习和复习。项目以 monorepo 形式开发，使用 Next.js、Prisma、PostgreSQL 等技术栈；生成类功能通过 AI Gateway 调用，本地开发可使用 Zoonk 的 Vercel 团队接入或自行配置 AI_GATEWAY_API_KEY。README 主要面向开发者，提供 pnpm 安装、数据库初始化、本地开发、测试与 i18n 工作流。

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

- 按用户目标生成含课程、练习、复习的每日学习计划
- 生成类功能统一经 AI Gateway 调用
- monorepo 开发工作流：Portless 本地多应用、Vitest/Playwright 测试、i18n 工具链
- 内置 Codex、T3 Code、Claude Code 的 Git worktree 自动配置

## 适用场景

- 给自己设定学习目标并获得逐日学习计划
- 参与该项目的本地开发与贡献
- 在多设备间预览部署的改动

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L1: Zoonk logo next to the text: Turn your goal into a daily learning plan.
> L25: No environment variable is required: the apps use local defaults, sign-in codes land in the local mailbox, and serv

## 星数曲线

```mermaid
xychart-beta
    title "zoonk/zoonk 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-27", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 156 --> 162
    line [157, 158, 159, 158, 159, 160, 161, 161]
```

2026-11-19 157 → 2026-12-18 161（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `57b185c55167` · [字段定义](../../DATASET.md)*
