# zoonk/zoonk

⭐ 161 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zoonk/zoonk) · [官网](https://zoonk.com) · 组织维护

**输入想学的内容，AI 生成课程与学习计划的教育应用**

面向学习者的应用：用户输入想学的主题，几分钟内获得第一课，随后生成完整学习计划。技术栈为 Next.js monorepo（pnpm 管理），依赖本机 PostgreSQL，课程与计划等生成内容经由 Vercel AI Gateway 调用模型，未配置的默认关闭，无需环境变量即可本地启动。提供登录码本地邮箱、E2E 测试、i18n 翻译脚本，并为 Codex/Claude Code 等 agent 配置了 worktree 自动初始化。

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

- 输入主题即可生成首课与后续学习计划
- 生成内容统一经由 Vercel AI Gateway
- 无需环境变量即可本地启动，未配置服务默认关闭
- 为 Codex/T3 Code/Claude Code 提供 worktree 自动配置

## 适用场景

- 想学一个新主题时快速获得入门课程
- 按生成的学习计划系统推进学习进度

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `f76d83c29561` · [字段定义](../../DATASET.md)*
