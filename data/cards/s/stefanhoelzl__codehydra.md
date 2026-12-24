# stefanhoelzl/codehydra

⭐ 20 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/stefanhoelzl/codehydra) · [官网](https://codehydra.stho.net) · 个人维护

**并行 AI 编码代理的多工作区 IDE：隔离运行与状态监控**

基于 git worktrees 的多工作区 IDE，用于同时运行多个 AI 编码代理：每个工作区拥有独立分支与独立代理，内置 Claude Code 与 OpenCode，实时监控各工作区代理状态并镜像到应用徽标。每个工作区附带完整 VSCodium 编辑器（含用户扩展、主题、设置），代理可通过内置 MCP 服务器执行 VS Code 命令、管理工作区生命周期。支持休眠、仓库钩子、工作区标签、快捷键导航，跨 Linux/macOS/Windows。需 Git 与 Claude Code 或 OpenCode 账户。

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

- 多个 AI 代理在独立 git worktree 工作区并行运行
- 内置 MCP 服务器：代理可创建/休眠/重启工作区并驱动编辑器
- 每个工作区附带完整 VSCodium 编辑器与用户扩展
- Alt+X 快捷键模式与实时代理状态徽标

## 适用场景

- 同时跑多个 AI 编码代理并行处理不同任务
- 在同一仓库下按分支隔离各代理的改动
- 通过 MCP 让代理自动管理工作区生命周期

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Run multiple AI coding assistants simultaneously in isolated git worktrees
> L88: Every workspace's agent is automatically connected to CodeHydra's `codehydra` MCP

## 星数曲线

```mermaid
xychart-beta
    title "stefanhoelzl/codehydra 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-25 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8d77b4796c46` · [字段定义](../../DATASET.md)*
