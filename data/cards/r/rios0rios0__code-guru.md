# rios0rios0/code-guru

⭐ 15 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rios0rios0/code-guru) · 个人维护

**面向开发团队的 AI 自动 PR 代码审查 CLI 工具**

基于 Go 的命令行工具，调用 AI（Anthropic Messages API、Claude Code CLI 或 OpenAI API）对 GitHub 与 Azure DevOps 上的 Pull Request 做自动代码审查，依据可配置的 Markdown 规则文件执行编码规范。支持单 PR、批量 review-all 与 discover 三种模式，审查时加载目标仓库的 AGENTS.md 作为项目上下文，可检出代码以 agentic 模式做多轮只读审查（规范、缺陷、安全、设计等六轮）。每次 PR 只审查一次，@code-guru 评论可触发复审并自动归档已解决线程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 AI 后端：Anthropic Messages API、Claude Code CLI、OpenAI API
- 基于 Markdown 规则文件与 YAML frontmatter 文件过滤的规则化审查
- agentic 模式检出整个仓库做六轮只读审查并带置信度过滤
- webhook 服务器可在 Kubernetes Job 中运行审查并带 FIFO 队列

## 适用场景

- 为 GitHub 组织的 PR 自动执行团队编码规范审查
- 在 Azure DevOps 项目中批量审查所有开放的 PR
- 通过 @code-guru 评论按需触发 PR 复审

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: A CLI tool that leverages AI (Anthropic Messages API, Claude Code CLI, or OpenAI API) to automatically review pull 
> L21: - Three AI backends: Anthropic Messages API, Claude Code CLI (`claude --print`), or OpenAI Chat Completions API

## 星数曲线

```mermaid
xychart-beta
    title "rios0rios0/code-guru 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `137c73a42066` · [字段定义](../../DATASET.md)*
