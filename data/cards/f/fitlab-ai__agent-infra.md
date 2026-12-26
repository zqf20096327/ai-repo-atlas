# fitlab-ai/agent-infra

⭐ 89 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fitlab-ai/agent-infra) · 组织维护 · 中文 README

**为 AI 编程代理提供统一任务生命周期与协作基础设施**

面向在同一仓库中混用多个 AI 编程 CLI 的团队，提供共享协作层：统一任务生命周期（分析→规划→编码→独立代码审查→PR）、统一的技能词汇、项目治理文件与隔离沙箱。Bootstrap CLI 完成项目初始化后，由 AI 技能驱动日常开发；模板变更可在保留项目自定义的情况下合并更新；任务数据以 append-only 快照归档以便审计。支持五种 Agent Client，切换工具时工作流状态保留。提供 npm、shell 脚本与 Homebrew 三种安装方式，需 Node.js 22.14+。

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

- 一条经分析自动选型的任务路径，每条路径均含独立 review-code
- 支持 Claude Code、Codex、Antigravity CLI、OpenCode、TraeCode CLI 五种 Agent Client，工具切换后状态保留
- 任务沙箱通过 broker 校验请求/清单/租约等后启动单请求执行器，任务目录仅限绑定任务写入
- 中英双语项目文档与 append-only 可验证的过程数据归档

## 适用场景

- 团队在同一仓库混用多个 AI 编程 CLI 时统一工作流
- 从 GitHub Issue 到合并 PR 的全流程任务管理
- 对 AI 实现过程留存可审计的证据快照

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Collaboration infrastructure for AI coding agents — skills, workflows, and sandboxes for Claude Code, Codex, Antigr
> L21: Teams increasingly mix Claude Code, Codex, Antigravity CLI, OpenCode, and other AI TUIs in the same repository, but
> L23: agent-infra standardizes that shared infrastructure. It gives every supported AI TUI the same task lifecycle, the s

## 星数曲线

```mermaid
xychart-beta
    title "fitlab-ai/agent-infra 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 87 --> 90
    line [88, 89, 89]
```

2026-11-27 88 → 2026-12-26 89（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bbf1adb5c807` · [字段定义](../../DATASET.md)*
