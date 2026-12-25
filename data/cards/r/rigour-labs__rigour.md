# rigour-labs/rigour

⭐ 31 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rigour-labs/rigour) · [官网](https://www.rigour.run/) · 组织维护

**给编码 agent 提供团队审查经验简报的 CLI 与 PR 机器人**

以 npm CLI 形式分发的编码代理辅助工具：在 agent 编辑前基于团队书面规则、历史审查与既往修复生成简报，推送前对分支做检查（类型检查、相关测试、凭证检测），并将修复提交转化为可复用的 lesson。lesson 通过用户自建的 Postgres 数据库跨团队共享。内置检查在本机运行且无需模型 key；如需模型审查可使用编码 agent 的登录或自选 provider。经 git pre-push hook 覆盖其他 agent 与终端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑前为 Claude Code、Codex、Cursor 生成带出处的简报（规则/lesson/既往修复）
- 推送前检查：证明性错误阻断，含真实凭证检测
- learn 命令将修复 commit 转化为检查并定位同类问题代码
- lesson 与决策存于用户自运行数据库，不含代码

## 适用场景

- 让编码 agent 在改动前了解团队的既往修复与规则
- 推送分支前拦截可证明的错误与真实凭证
- 把一次 bug 修复沉淀为团队 lesson，避免重复踩坑

## 场景标签

`Agent 记忆` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Rigour briefs your coding agent before it edits, using your team's own review history.** It reads your fixes,
> L41: Run these in any Git repository. None of them needs an AI model or an API key.
> L85: - **Claude Code, Codex and Cursor:** briefed by themselves at the start of each task and before the first edit to e

## 星数曲线

```mermaid
xychart-beta
    title "rigour-labs/rigour 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-25"]
    y-axis "stars" 28 --> 32
    line [29, 31, 31]
```

2026-11-22 29 → 2026-12-25 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3068429593bd` · [字段定义](../../DATASET.md)*
