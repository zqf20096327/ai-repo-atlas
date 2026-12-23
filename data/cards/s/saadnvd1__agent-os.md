# saadnvd1/agent-os

⭐ 19 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/saadnvd1/agent-os) · [官网](https://runagentos.com) · 个人维护

**自托管的 AI 编码 agent 会话管理平台，手机可查控**

一个自托管的 Web 应用，为 Claude Code、Codex、OpenCode 等 AI 编码 agent 提供统一管理界面：每个工作区配备编排器聊天，任务以独立 worktree/分支运行并以 pull request 收尾，经人工闸门审查合并；支持多窗格终端、git 面板、会话搜索、任务队列与多机互联。整个应用适配手机操作，并提供 iPhone 应用与 Connect 远程访问服务（含免费与付费档）。需 Node.js 22+、git、tmux 及至少一个 agent CLI。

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

- 为每个工作区提供编排器聊天，管理任务、审查与合并 PR
- 任务以独立 worktree、分支和端口运行，队列按优先级与机器负载排序
- 整站适配手机操作，提供 iPhone 应用与 QR 配对
- Connect 服务经 Cloudflare 隧道提供免路由器配置的远程访问

## 适用场景

- 在手机上查看和推进多台机器上运行的 AI 编码任务
- 并行运行多个编码 agent 会话并统一审查其产出
- 让编排器自动处理阻塞的 agent 并按闸门合并 PR

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A self-hosted home for your AI coding agents. Run Claude Code, Codex,
> L16: - **An orchestrator for each workspace.** A chat that starts tasks, answers blocked agents, and merges pull request
> L54: You need Node.js 22+, git, tmux, and at least one agent CLI (the installer offers to set up what's missing).

## 星数曲线

```mermaid
xychart-beta
    title "saadnvd1/agent-os 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-03", "2026-12-22", "2026-12-23"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-24 16 → 2026-12-23 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `57343a79b116` · [字段定义](../../DATASET.md)*
