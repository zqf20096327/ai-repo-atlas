# zoonk/zoonk

⭐ 159 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/zoonk/zoonk) · [官网](https://zoonk.com) · 组织维护

**AI 学习应用：把目标转成每日学习计划**

Zoonk 是一个学习类 Web 应用：用户用自己的话描述目标，应用生成到指定日期为止的每日学习计划，包含课程、练习与复习（L3）。面向想按计划学习的终端用户。技术栈为 Next.js/Prisma/PostgreSQL monorepo，计划与课程的生成通过 Vercel AI Gateway 完成，可链接 Zoonk 的 Vercel 团队或自备 AI_GATEWAY_API_KEY（L25）。README 面向本地开发与贡献者，需 Node.js v26、pnpm v12 与本地 PostgreSQL v18，未提供托管安装包。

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

- 自然语言输入目标，生成含课程、练习、复习的每日计划
- 生成内容经 Vercel AI Gateway，可自备 AI_GATEWAY_API_KEY
- 无需环境变量即可本地运行，未配置的服务保持关闭
- 为 Codex、T3 Code、Claude Code 等提供 worktree 自动化配置

## 适用场景

- 为备考或技能目标生成每日课程与复习计划
- 本地部署并参与该学习应用的开发贡献

## 场景标签

 · 领域:教育/AI 学习应用

## 证据(README 行号)

> L3:  Tell us your goal in your own words. Zoonk plans every day until your date, with lessons, practice and reviews shap
> L25: No environment variable is required: the apps use local defaults, sign-in codes land in the local mailbox, and serv

## 星数曲线

```mermaid
xychart-beta
    title "zoonk/zoonk 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-26", "2026-11-27", "2026-12-05"]
    y-axis "stars" 155 --> 160
    line [156, 158, 157, 156, 157, 158, 159, 159]
```

2026-11-02 156 → 2026-12-05 159（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `30dbe2907edd` · [字段定义](../../DATASET.md)*
