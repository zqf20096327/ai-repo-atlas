# fitlab-ai/agent-infra

⭐ 89 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/fitlab-ai/agent-infra) · 组织维护 · 中文 README

**为多 AI 编程代理提供统一任务生命周期与协作基础设施**

一个 npm 发布的 CLI + 模板框架，为在同一仓库中混用 Claude Code、Codex、Antigravity CLI、OpenCode 等 AI TUI 的团队提供共享基础设施：统一任务生命周期（analyze→plan→code→review-code，按风险选择精简/标准/完整路径）、统一技能词汇与项目治理文件、任务绑定沙箱及代理边界校验、append-only 过程数据归档，并支持飞书 IM 命令桥接与中英双语项目文档。安装后 ai init 初始化项目，再由各 TUI 内运行 update-agent-infra 渲染托管文件。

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

- 多种 AI TUI 共享同一任务生命周期与技能词汇，可中途切换工具
- 按风险选择精简/标准/完整路径，每条路径含独立 review-code
- 任务绑定沙箱：broker 校验请求、清单、租约后才启动单请求执行器
- append-only、可验证的任务与 GitHub 证据归档

## 适用场景

- 团队在同一仓库混用多个 AI 编码工具时统一工作流
- 从 GitHub Issue 发起任务并走完分析、评审到合并 PR 的流程
- 需要可审计的任务历史与代码评审记录的工程团队

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Collaboration infrastructure for AI coding agents — skills, workflows, and sandboxes for Claude Code, Codex, Antigr
> L23: agent-infra standardizes that shared infrastructure. It gives every supported AI TUI the same task lifecycle, the s

## 星数曲线

```mermaid
xychart-beta
    title "fitlab-ai/agent-infra 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-10", "2026-12-18"]
    y-axis "stars" 87 --> 90
    line [88, 89, 89]
```

2026-11-19 88 → 2026-12-18 89（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `97f3a3f1a5fc` · [字段定义](../../DATASET.md)*
