# zoonk/zoonk

⭐ 161 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zoonk/zoonk) · [官网](https://zoonk.com) · 组织维护

**输入想学的内容，AI 生成第一课与学习计划的学习应用**

Zoonk 是一个学习类 Web 应用：用户输入想学习的主题，几分钟内生成第一节课，随后给出完整学习计划。课程与计划等内容生成通过 Vercel AI Gateway 完成，可用官方团队凭证或自设 AI_GATEWAY_API_KEY。技术栈为 Next.js monorepo（pnpm 管理）、Prisma、PostgreSQL、better-auth、Tailwind/shadcn-ui，本地开发无需环境变量，登录验证码落在本地邮箱，未配置的服务保持关闭。支持 Portless 多应用本地开发、Git worktree 自动化（集成 Codex/T3 Code/Claude Code）、预览部署与 i18n。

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

- 输入主题自动生成第一节课与后续学习计划
- 生成内容统一走 Vercel AI Gateway，可用自有 AI_GATEWAY_API_KEY
- Codex/T3 Code/Claude Code 创建 worktree 时自动执行 pnpm worktree:setup
- 本地默认配置开箱即用：无需环境变量，未配置服务自动关闭

## 适用场景

- 我想学一门新主题，让它生成第一课和学习计划
- 在自己机器上跑起来本地开发并参与贡献
- 用另一台手机通过 PR 预览部署查看改动效果

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  Type what you want to learn. Your first lesson is ready in a few minutes, and a study plan follows it.
> L25: No environment variable is required: the apps use local defaults, sign-in codes land in the local mailbox, and serv

## 星数曲线

```mermaid
xychart-beta
    title "zoonk/zoonk 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-24"]
    y-axis "stars" 156 --> 162
    line [157, 158, 159, 158, 159, 160, 161, 161]
```

2026-11-25 157 → 2026-12-24 161（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `78aec4ca9e1e` · [字段定义](../../DATASET.md)*
