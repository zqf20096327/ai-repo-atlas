# darkroomengineering/engine

⭐ 59 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/darkroomengineering/engine) · 组织维护

**为 Claude Code/Codex/Antigravity 安装统一工程规范与工作流**

一个配置安装器：向 Claude Code、Codex CLI 和 Google Antigravity 写入共享的工程标准、任务工作流、安全检查与验证门槛，安装时保留个人配置并支持回滚。提供 fix/build/review/proof-of-work/land/handoff 等 skill，长任务分派给后台专项 agent（探索/实现/测试/审查/安全）。默认安装通用 Core 层，团队可选 --darkroom 层；通过 npx、shell 脚本或 PowerShell 安装。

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

- 一条安装命令为 Claude Code、Codex CLI、Google Antigravity 写入共享配置
- skill 工作流：/fix、/build、/dr-review、/proof-of-work、/land、/handoff
- 多文件/安全敏感任务分派给后台专项 agent 并回报
- 支持 --status 健康检查与 --rollback 回滚

## 适用场景

- 给团队的多台机器配置统一的 AI 编码助手规范
- 让 'fix this bug' 走先定位原因再修复的工作流
- 提交前强制跑真实 typecheck、lint 与测试作为验证门槛

## 场景标签

 · 领域:开发者工具/AI 编码助手配置

## 证据(README 行号)

> L3: Engine gives Claude Code, Codex, and Google Antigravity shared engineering
> L64: The default target starts with Claude Code and detects `codex` and `agy` on `PATH`.

## 星数曲线

```mermaid
xychart-beta
    title "darkroomengineering/engine 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-17", "2026-12-18", "2026-12-26", "2027-01-01"]
    y-axis "stars" 56 --> 60
    line [58, 57, 58, 59, 59]
```

2026-12-13 58 → 2027-01-01 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f299ed00a457` · [字段定义](../../DATASET.md)*
