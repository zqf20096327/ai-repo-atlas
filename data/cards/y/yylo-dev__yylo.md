# yylo-dev/yylo

⭐ 70 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/yylo-dev/yylo) · [官网](https://yylo.dev) · 个人维护

**面向开发者的编码 agent 编排 CLI：统一入口运行多家后端**

YYLO 是一个终端/浏览器双端的编码 agent 编排 CLI，用户自带订阅，通过官方后端（Pi、Antigravity、Claude Code、Codex）运行 agent，避免绑定单一供应商。提供 Workflows（内联循环与 YAML 工作流，可串联多后端与 shell 检查）、YYLO Ledger（Git 原生的任务/知识存储，prompt 内引用 ##ID 自动注入上下文）、本地 Web UI（浏览器聊天、tmux 持久会话、语音输入），以及 Simple/Advanced 两种工作区模式（后者含任务 worktree 隔离与 Git 合并生命周期）。需 Node.js 20.10+，MIT 许可。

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

- 一个 CLI/Web 入口切换 Pi、Antigravity、Claude Code、Codex 四种官方后端
- 内联 loop 与 YAML 工作流，支持多后端串联、迭代上限与错误继续策略
- Git 原生 Ledger 存储任务/工作流，prompt 内 ##ID 引用自动注入上下文
- Advanced 模式提供任务 worktree 隔离与确定性 Git 合并

## 适用场景

- 在不同编码 agent 后端之间切换而不迁移项目上下文
- 用 YAML 工作流串联多 agent 步骤与测试实现自动化迭代
- 以 Git 仓库作为任务、决策与自动化流程的单一事实来源
- 浏览器中管理多个项目的 agent 会话

## 场景标签

`工作流自动化` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source Agent Harness with your choice of official coding-agent backends — without vendor lock-in.**
> L5: YYLO lets you run coding agents from the terminal or browser using **Pi**, **Antigravity**, **Claude Code**, or **Co
> L64: YYLO delegates execution to each provider's official backend CLI/runtime. Install and sign in with the official too

## 星数曲线

```mermaid
xychart-beta
    title "yylo-dev/yylo 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 68 --> 71
    line [69, 70, 70]
```

2026-12-02 69 → 2027-01-01 70（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7c850305519f` · [字段定义](../../DATASET.md)*
