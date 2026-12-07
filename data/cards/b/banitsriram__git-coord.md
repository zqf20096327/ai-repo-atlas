# banitsriram/git-coord

⭐ 6 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/banitsriram/git-coord) · 个人维护

**让多个 AI 编码代理在同一仓库协作而不互相覆盖的 git 协调工具**

git-coord 在同一仓库内协调多个 AI 编码代理的文件编辑：通过文件/函数级声明（claim）、等待队列与提交守卫（git hook）实现同一时间一个文件只有一个持有者，代理被拒时得到持有者信息并转做其他就绪任务；工作仅在 commit 并 push 后移交，后续代理需先合并。实现上用一个 coord 分支存持有与任务状态，每个动作为一次原子提交，无需服务器或数据库。以 Claude Code/Codex/Copilot CLI 插件、Gemini 扩展或 Python 脚本（git clone）形式安装，依赖 git 与 Python 3.9+。限制：未声明的逻辑冲突（如未 uses 的 API 变更）无法捕获，同一会话内的子代理被视为一个代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件/函数级声明与公平队列，编辑被拒时告知持有者与时长
- coord 分支 + 原子提交实现协调，无服务器无数据库
- git hook 提交守卫拦截未持有的提交，对任何工具或人生效
- AGENTS.md 方式支持未内置钩子的工具（Aider、Cline 等）

## 适用场景

- 同时运行多个 AI 编码代理改同一仓库时避免互相覆盖
- 多台机器/操作系统的代理通过现有 git remote 协作
- 给未内置钩子支持的工具写入协调规则并由提交守卫兜底

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Two AI agents in different tools want the same file. git-coord gives it to one, puts the other in line with a heads
> L21: **git-coord makes that collision impossible.** Every file has one owner at a time. Everyone else waits in a fair
> L109: 1. **The `coord` branch.** git-coord keeps a small `coord` branch with who holds what, who's waiting, the task
> L113: 3. **Hooks in each tool** check edits before they happen and pass on notices: your turn, someone's waiting, a

## 星数曲线

```mermaid
xychart-beta
    title "banitsriram/git-coord 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-03 6 → 2026-12-07 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `24df9961e821` · [字段定义](../../DATASET.md)*
