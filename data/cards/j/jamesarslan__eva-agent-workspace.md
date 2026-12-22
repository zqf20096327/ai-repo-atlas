# jamesarslan/eva-agent-workspace

⭐ 10 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/jamesarslan/eva-agent-workspace) · [官网](https://jamesarslan.github.io/eva-agent-workspace/) · 个人维护

**本地运行的个人 AI 工作台，托管和审批编码 agent 任务**

Eva 是一个运行在用户自己计算机上的私有 AI 工作空间，由后台服务器（eva-d）、命令行（eva）和 agent 运行工作台（wb）组成，用 Rust 编写，MIT 许可，覆盖 Linux/macOS/Windows。它把 Claude Code、Codex 等编码 agent 作为可检查、可重复的任务运行：factory 把代码目录转成配方，worker 在独立 Git worktree 中执行，检查通过后工作停在分支上。三级安全级别控制 agent 权限，最高级仅能在本机开启；审批可在浏览器或手机完成。无操作系统沙箱，worker 以用户账户运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编码 agent（Claude Code、Codex 等）以带检查的可重复任务运行，工作在独立 Git worktree
- 三级安全级别，从'先询问'到'从不询问'，最高级只能在本机切换
- 浏览器/手机远程审批，本地服务器默认只监听 127.0.0.1
- 支持本地模型：硬件检查、模型推荐、复用已运行的 Ollama 或 llama-server

## 适用场景

- 在自己机器上以受控方式运行编码 agent 完成任务
- 通过手机审批 agent 的高风险操作
- 用本地模型驱动 agent，数据不出本机
- 通过 SSH 把任务分发到其他机器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  Coding agents such as Claude Code and Codex do real work as checked, repeatable jobs on machines you own, and ask y
> L19: - **Agents as checked jobs.** A *factory* turns a code folder into a repeatable recipe: a worker does the task in i
> L104: - **Software factory.** `eva look <folder>` inspects a folder read-only and proposes how to check a change. `eva f

## 星数曲线

```mermaid
xychart-beta
    title "jamesarslan/eva-agent-workspace 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-17", "2026-12-22"]
    y-axis "stars" 4 --> 11
    line [5, 9, 10, 10]
```

2026-12-09 5 → 2026-12-22 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2be09733d6dc` · [字段定义](../../DATASET.md)*
