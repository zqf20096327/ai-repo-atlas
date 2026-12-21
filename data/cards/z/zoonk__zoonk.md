# zoonk/zoonk

⭐ 161 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/zoonk/zoonk) · [官网](https://zoonk.com) · 组织维护

**输入学习目标，生成每日学习计划的应用**

Zoonk 是一个学习类 Web 应用：用户用自己的话描述目标，应用按目标日期生成每日计划，包含课程、练习和复习内容。生成类功能（计划与课程）通过 Vercel AI Gateway 调用模型，可使用 Zoonk 的 Vercel 团队接入或自行配置 AI_GATEWAY_API_KEY。技术栈为 Next.js monorepo（pnpm + Prisma + PostgreSQL），README 主要面向本地开发与贡献者，涵盖依赖安装、数据库初始化、开发/构建/测试命令、Git worktree 支持，以及供 Codex、T3 Code、Claude Code 等 agent 使用的工作树配置。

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

- 按目标与截止日期生成每日学习计划、课程、练习与复习
- 生成类功能统一走 Vercel AI Gateway，可自配 AI_GATEWAY_API_KEY
- 零环境变量即可本地启动，未配置的服务自动关闭
- 为 Codex / T3 Code / Claude Code 提供 worktree 自动化配置

## 适用场景

- 为某个学习目标（如备考、学语言）生成每日计划并跟练
- 开发者本地跑起该应用进行二次开发或贡献
- 让 AI agent 在 worktree 中协助开发该项目

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  Tell us your goal in your own words. Zoonk plans every day until your date, with lessons, practice and reviews shap
> L25: No environment variable is required: the apps use local defaults, sign-in codes land in the local mailbox, and serv

## 星数曲线

```mermaid
xychart-beta
    title "zoonk/zoonk 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-21"]
    y-axis "stars" 156 --> 162
    line [157, 158, 159, 158, 159, 160, 161, 161]
```

2026-11-22 157 → 2026-12-21 161（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8e91a0906b3c` · [字段定义](../../DATASET.md)*
