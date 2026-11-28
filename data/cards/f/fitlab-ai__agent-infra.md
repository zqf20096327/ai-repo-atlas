# fitlab-ai/agent-infra

⭐ 88 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/fitlab-ai/agent-infra) · 组织维护 · 中文 README

**为 AI 编程代理提供统一任务生命周期与技能基础设施**

面向在同一仓库中混用多个 AI 编程 CLI（Claude Code、Codex、Antigravity CLI、OpenCode 等）的团队，提供共享协作层：统一的任务生命周期（analyze→plan→code→review-code 三档风险路径）、统一的技能词汇与治理文件、任务级隔离沙箱、可审计的流程数据归档，以及飞书 IM 命令桥接。通过 Bootstrap CLI 初始化项目，之后由 AI 技能驱动日常工作；各 TUI 命令前缀不同但工作流语义一致，任务状态可跨工具切换延续。MIT 许可，npm/Homebrew/shell 三种安装方式。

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

- 一条从 Issue 到合并 PR 的任务生命周期，按风险选择三档路径
- 任务级沙箱经 broker 校验后执行单请求 executor，写入原子落地
- 多 AI TUI 共享同一技能与治理文件，工具切换时工作流状态跟随
- 飞书消息桥接到内置命令、任务只读视图与沙箱管理

## 适用场景

- 团队在同一仓库混用多个 AI 编程 CLI 时统一流程
- 从 GitHub Issue 自动生成任务并走分析与评审后出 PR
- 需要任务历史与实现证据可审计的开发流程

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Collaboration infrastructure for AI coding agents — skills, workflows, and sandboxes for Claude Code, Codex, Antigr
> L23: agent-infra standardizes that shared infrastructure. It gives every supported AI TUI the same task lifecycle, the s
> L84: - **Multi-AI collaboration**: one shared operating model for Claude Code, Codex, Antigravity CLI, and OpenCode

## 星数曲线

```mermaid
xychart-beta
    title "fitlab-ai/agent-infra 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-28"]
    y-axis "stars" 85 --> 89
    line [86, 87, 86, 87, 88, 88]
```

2026-10-26 86 → 2026-11-28 88（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `43000150bc4d` · [字段定义](../../DATASET.md)*
