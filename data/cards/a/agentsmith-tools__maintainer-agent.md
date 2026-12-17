# agentsmith-tools/maintainer-agent

⭐ 87 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/agentsmith-tools/maintainer-agent) · [官网](https://agentsmith-tools.github.io/maintainer-agent/) · 个人维护

**给开源仓库的无人值守 AI 维护者：审 PR、发 issue、按证据合并**

面向开源仓库维护者的无人值守维护 agent：定时运行 Claude Code（或 Codex、Cursor、opencode）来审阅 pull request、建 issue、审计 tracker、加固 CI、清理已合并分支并提示发布时机，结果发布到 GitHub。关键机制是分层遏制：默认 POST=off 拒绝所有 GitHub 写动词；合并不走 gh pr merge，而是由 maintainer-merge 基于变异验证（守卫被改动后测试必须变红）签发的 receipt 与七项条件决定，且后端 deny 列表封禁 91 个写动词。用 git clone 加 new-profile.sh/install.sh 安装。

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

- 定时驱动 Claude Code/Codex/Cursor/opencode 执行维护任务并发布到 GitHub
- 默认 POST=off：所有 GitHub 写动词被 settings deny 拒绝，先离线试运行
- 合并凭据制：变异验证守卫失败才签 receipt，七项条件齐备才合并
- Dependabot PR 专用路径：semver 分类并给出 rebase/wait/verify/human 等下一步

## 适用场景

- 让 AI 按计划审阅和合并我的开源仓库 PR
- 自动整理 issue、清理已合并分支并提示该发版了
- 在无人值守自动化下控制 AI 的写权限与误操作风险

## 场景标签

`代码审查` `编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: An unattended maintainer for an open-source repository. It runs Claude Code (or
> L16: release is owed. It posts the results to GitHub for real.

## 星数曲线

```mermaid
xychart-beta
    title "agentsmith-tools/maintainer-agent 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 6 --> 94
    line [13, 19, 20, 54, 59, 66, 70, 77, 78, 80, 82, 83, 85, 87]
```

2026-11-21 13 → 2026-12-17 87（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `31d3e7fd8c29` · [字段定义](../../DATASET.md)*
