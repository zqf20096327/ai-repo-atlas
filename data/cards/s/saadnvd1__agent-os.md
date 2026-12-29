# saadnvd1/agent-os

⭐ 22 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/saadnvd1/agent-os) · [官网](https://runagentos.com) · 个人维护

**自托管的 AI 编码会话管理面板，手机上编排多个编码 agent**

一个自托管的 Web 应用，用于在统一界面并行运行 Claude Code、Codex、OpenCode 等编码 agent CLI。每个工作区提供编排器聊天，任务以 pull request 结束并经门控合并；每个任务有独立 worktree、分支与端口，队列按优先级与机器负载排序。支持多面板终端、git 面板、全文搜索、会话书签、健康监视与自动更新。提供 iPhone App 与 Connect 服务（免费档与 Pro 付费档）实现跨网络手机访问。安装需 Node.js 22+、git、tmux 及至少一个 agent CLI。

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

- 多 agent 并行会话与编排器聊天，任务经门控合并为 PR
- 移动端适配，提供 iPhone App 与 Connect 远程访问
- 任务队列按优先级与机器负载调度，支持多机互联
- 会话全文搜索、书签、健康监视与自动更新

## 适用场景

- 在手机上查看和推进多个 AI 编码任务
- 让多个编码 agent 并行工作并经审查合并 PR
- 通过 Connect 从任意网络访问家里的开发机

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A self-hosted home for your AI coding agents. Run Claude Code, Codex,
> L16: - **An orchestrator for each workspace.** A chat that starts tasks, answers blocked agents, and merges pull request
> L76: AgentOS Connect is live. It gives your machine a private address at runagentos.com, so your phone reaches it from a

## 星数曲线

```mermaid
xychart-beta
    title "saadnvd1/agent-os 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 16 --> 23
    line [17, 18, 19, 20, 22, 22]
```

2026-11-30 17 → 2026-12-29 22（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5580dd57d18f` · [字段定义](../../DATASET.md)*
