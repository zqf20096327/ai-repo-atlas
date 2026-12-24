# monkilabs/opencastle

⭐ 84 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/monkilabs/opencastle) · [官网](http://www.opencastle.dev/) · 个人维护

**团队共享 AI 编码助手指令/技能/记忆的仓库层工具**

OpenCastle 将 AI 编码助手的指令、技能、agent 定义与策略放入代码仓库，编译为各助手（Claude Code、Copilot、Cursor、Windsurf、OpenCode、Codex CLI、Antigravity）的原生格式；agent 停止时通过 hook 将项目相关记忆沉淀为 lesson，随 PR 评审并在队友任务前自动加载。自身不运行 agent 或基础设施，需要 Node.js 22.5+、一个仓库、git 和至少一个助手。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 把助手记忆编译为 7 种助手的原生格式并生成 lock 文件供 CI 校验漂移
- Claude Code/VS Code hook 在 agent 停止时把项目知识沉淀为 lesson 随 PR 评审
- 13 个角色 agent 定义、18 个领域技能、33 个工具集成按需加载
- Convoy 引擎在 git worktree 中并行执行多步任务（实验性）

## 适用场景

- 新成员克隆仓库后助手指令、技能开箱即用
- 团队把编码约定与踩坑经验作为 lesson 随 PR 共享
- CI 中用 sync --check 检测助手配置漂移
- 多仓库统一组织的 baseline 与策略管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: OpenCastle makes it the team's. Instructions, skills and agents live in the
> L37: **With the tools you have, or on its own.** OpenCastle runs no agent, no
> L38: infrastructure and no search; it is the team's layer under the ones you already

## 星数曲线

```mermaid
xychart-beta
    title "monkilabs/opencastle 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 80 --> 85
    line [81, 82, 83, 84, 83, 84, 84]
```

2026-11-25 81 → 2026-12-24 84（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b27f558417ec` · [字段定义](../../DATASET.md)*
