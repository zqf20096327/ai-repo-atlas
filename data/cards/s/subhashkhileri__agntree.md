# subhashkhileri/agntree

⭐ 10 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/subhashkhileri/agntree) · [官网](https://subhashkhileri.github.io/agntree/) · 个人维护

**在 VS Code 侧边栏统一管理多个编码 agent 会话的工具**

VS Code 与 Cursor 扩展，把 Claude Code、Codex、opencode、Pi 四个编码 agent 的会话集中在同一侧边栏，按仓库与 git worktree 分组；支持并行运行 agent、一键恢复会话、fork 对话到新分支/worktree、自然语言查找历史会话、变更 diff 查看与等待通知。通过各 agent 自身的会话存储读取数据，不复制格式，卸载后会话仍可从命令行恢复。要求 VS Code 1.93+、git 及至少一个 agent CLI。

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

- 集中管理 Claude Code/Codex/opencode/Pi 会话，按仓库与 worktree 分组
- 基于 git worktree 并行运行 agent，避免编辑冲突
- 会话 fork 保留完整对话上下文
- 自然语言查找历史会话（通过所选 agent 只读搜索）

## 适用场景

- 在编辑器内并行运行多个编码 agent 处理不同任务
- 恢复或 fork 之前的 agent 会话尝试不同方案
- 按 PR 创建 worktree 并在其中启动 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Run every coding agent without leaving VS Code.** Agntree is a free, open-source extension for VS Code and Cursor 
> L117: |Agent|Start and resume|Fork|Auto-import|Find Session|Notifications|VS Code panel|
> L126: Each agent keeps its own sessions. Agntree reads them through the interface that agent supports and copies nothing

## 星数曲线

```mermaid
xychart-beta
    title "subhashkhileri/agntree 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d0326e5d6136` · [字段定义](../../DATASET.md)*
