# zoonk/zoonk

⭐ 159 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zoonk/zoonk) · [官网](https://zoonk.com) · 组织维护

**把学习目标转为每日学习计划的 AI 应用**

Zoonk 是一个 Web 应用：用户用自己的话描述目标，应用据此生成到截止日期为止的每日学习计划，包含课程、练习与复习内容。仓库以 monorepo 形式提供，需本地运行 Node.js v26、pnpm v12 与 PostgreSQL v18；生成类功能经由 AI Gateway，可用 Zoonk 的 Vercel 团队账号或自设 AI_GATEWAY_API_KEY 启用，未配置的服务保持关闭且无需环境变量。README 面向自托管与贡献场景，提供开发、测试、E2E、i18n 等脚本，并支持 Codex/T3 Code/Claude Code 的 git worktree 自动设置。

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

- 按用户目标生成含课程、练习、复习的每日计划
- 生成类功能走 AI Gateway，可用自有 AI_GATEWAY_API_KEY 接入
- 无需环境变量即可本地运行，未配置服务自动关闭
- 提供 pnpm 脚本覆盖 lint、typecheck、单元与 E2E 测试、i18n

## 适用场景

- 为备考或技能学习制定每日学习计划
- 自托管一个 AI 生成课程的学习应用
- 为学习内容生成配套练习与复习安排

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L1: Zoonk logo next to the text: Turn your goal into a daily learning plan.
> L3:  Tell us your goal in your own words. Zoonk plans every day until your date, with lessons, practice and reviews shap
> L25: No environment variable is required: the apps use local defaults, sign-in codes land in the local mailbox, and serv

## 星数曲线

```mermaid
xychart-beta
    title "zoonk/zoonk 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-26", "2026-11-27", "2026-12-07"]
    y-axis "stars" 155 --> 160
    line [158, 157, 156, 157, 158, 159, 159]
```

2026-11-07 158 → 2026-12-07 159（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `b3173f2d7bbb` · [字段定义](../../DATASET.md)*
