# TOMOSIA-VIETNAM/open-pr

⭐ 46 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/TOMOSIA-VIETNAM/open-pr) · [官网](https://open-pr.vercel.app) · 组织维护 · 中文 README

**给开发者提供在 PR 上直接运行的 AI 代码审查插件**

一个运行在 Claude Code、Cursor、Codex、Gemini CLI、Antigravity 等 agent CLI 中的开源插件，将代码审查结果以 overview、行级评论（含建议修改）与 fix 后回复三部分直接发布到 GitHub/GitLab/Bitbucket 的 PR 上。通过读取仓库 README/CLAUDE.md/AGENTS.md/docs 学习项目规范，团队成员的纠正会写入记忆带入下次运行；/open-pr:fix 限制为恰好 1 个 commit、不 force-push、每条线程回复一次。插件本身不带凭据，经由用户已登录的 vendor CLI 读写 PR，支持 watcher 模式响应 /open-pr 评论。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次请求发布 1 条 review，含行级建议修改与 fix 后线程回复
- 读取 README/CLAUDE.md/AGENTS.md/docs/wiki 学习仓库规范，团队规则优先
- /open-pr:fix 限定 1 个 commit、不改写历史、逐线程回复
- 支持 GitHub、GitLab（含自托管）、Bitbucket Cloud 的 PR URL 格式

## 适用场景

- AI 编码提速后让第一轮代码审查直接落在 PR 上供团队查看
- 通过 /open-pr 评论触发 watcher 自动审查并一键 Fix now
- 让审查遵循团队自己的规范而非通用规则

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  AI code review that lands directly on your PR.
> L36: - **Open source, no `open-pr` service** — MIT-licensed, no `open-pr` server or bot account; it runs in the agent CL
> L42: **1. A vendor CLI, logged in.** The plugin carries no credential of its own — it reads the PR and posts the review 

## 星数曲线

```mermaid
xychart-beta
    title "TOMOSIA-VIETNAM/open-pr 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-15", "2026-12-01"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 46]
```

2026-10-29 44 → 2026-12-01 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6200ab9bc722` · [字段定义](../../DATASET.md)*
