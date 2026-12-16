# nclsndr/tack

⭐ 3 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/nclsndr/tack) · [官网](https://tackup.dev) · 个人维护

**把团队 agent 技能与文档统一链接到各 agent 工具的 CLI**

Tack 是一个开源 CLI，将用户与团队自有的 agent 技能、命令、文档和脚本（存放在文件夹与 Git 仓库中）合并为一份 setup，并将其链接进每个 agent harness、项目和 Git worktree，链接前先展示计划。支持 Skills/Agents/Docs/Scripts/Profiles 五类资源；文档与脚本为扩展，需单独启用；更改链接的命令先显示计划，加 --apply 才写入。运行于 macOS/Linux，需 Node 22.23+ 或 Bun。文档站为 tackup.dev。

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

- 将多个来源合并为一份 setup，统一链接到各 agent harness、项目与 worktree
- 更改链接的命令先展示计划，需 --apply 才执行
- 支持 CI runner 与远程 agent 使用的 bundle 文件
- 提供 tack doctor 检查 setup 并给出后续命令

## 适用场景

- 团队技能在多仓库、多机器间同步而不再逐份拷贝
- 统一管理个人与团队的 agent 技能来源
- 把文档与脚本带入每个 worktree 和 CI 运行环境

## 场景标签

 · 领域:开发者工具/AI agent 工作流

## 证据(README 行号)

> L11:  Combine your team's skills and docs with your own. Tack links them into every agent harness you use.
> L26: Tack combines your own sources with your team's into one setup. It keeps one copy of each skill,
> L27: where you maintain it, and links it where it is needed: into the agent harness each teammate uses,

## 星数曲线

```mermaid
xychart-beta
    title "nclsndr/tack 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `03f2c02e47d3` · [字段定义](../../DATASET.md)*
