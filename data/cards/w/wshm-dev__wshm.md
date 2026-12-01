# wshm-dev/wshm

⭐ 95 · Rust · Apache-2.0 · 推送 2026-11-07 · [GitHub](https://github.com/wshm-dev/wshm) · [官网](https://wshm.dev) · 组织维护

**自托管仓库 Agent：为多平台 Git 仓库自动化 issue 分诊与 PR 分析**

单个 Rust 二进制的自托管仓库 Agent，面向需要维护大量 issue 与 PR 的开发团队。通过守护进程同步 GitHub/GitLab/Gitea/Azure DevOps 仓库，事件流入管线：AI issue 分类打标、PR 风险分析、行内代码评审、从 issue 生成修复 PR、评分合并队列、PR 健康检查（重复/僵尸）、健康报告与通知导出。提供 CLI、TUI、Web 仪表盘四种界面。AI 密钥由用户自备（订阅 OAuth 或 API key），数据本地存储于 SQLite；企业版另提供 PostgreSQL 多副本、Vault 密钥与对象存储导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制提供 issue 分诊、PR 分析、合并队列、自动修复、工作流自动化五类功能
- 支持 14 种 AI 接入方式：Anthropic/OpenAI 等 API、Claude 订阅 OAuth、Ollama/llama.cpp 本地模型
- 支持 GitHub、GitLab、Gitea/Forgejo、Azure DevOps 四类 Git 平台
- CLI/TUI/守护进程/嵌入式 Web 仪表盘四种界面，数据存于本地 SQLite

## 适用场景

- 自动分类打标积压的 issue 并给出置信度分数
- PR 合并前生成风险等级与评审清单，按阈值自动合并
- 从 issue 描述自动生成修复草稿 PR
- 通过 Discord/Slack/Teams 接收仓库运行摘要通知

## 场景标签

`工作流自动化` `代码审查` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Five tools in one binary.** AI code review, merge queue, issue auto-fix, workflow automation, and triage — all in 
> L9: Works with GitHub, GitLab, Gitea, and Azure DevOps. Plug in Claude Max, OpenAI, or a local Ollama — your call. Your 
> L152: - **14 AI providers** — Anthropic, OpenAI, Google, Mistral, Groq, DeepSeek, xAI, Ollama (local), llama.cpp, and mo

## 星数曲线

```mermaid
xychart-beta
    title "wshm-dev/wshm 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-26", "2026-12-01"]
    y-axis "stars" 85 --> 96
    line [86, 87, 86, 90, 91, 92, 93, 95, 95]
```

2026-10-29 86 → 2026-12-01 95（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `9d3a7b651e97` · [字段定义](../../DATASET.md)*
