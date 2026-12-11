# kunci115/tasklane

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/kunci115/tasklane) · 个人维护

**自托管的 GitHub issue→经审查 PR 的 AI agent 编排管线**

自托管管线：打开 GitHub issue 后，由编码 agent 在一次性 git worktree 中开发变更，tasklane 按固定风险规则评分，风险变更等待人工审批（审批绑定 diff 哈希），随后开启 PR、运行 CI、由第二个 agent 审查，只合并被审查的确切 commit。本体是编排层而非 agent：提供持久化任务队列（Postgres SKIP LOCKED）、重试、审计日志与由守护进程直接服务的 Web 控制台。核心用 Rust 编写，agent 引擎可插拔。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定风险规则判定风险等级，模型只能提高不能降低，定时器不能批准
- 审批绑定 plan/diff 哈希，改动一行即失效
- agent 不持密钥：以只读或无密钥的隔离 Docker 容器运行，短生命周期单仓库令牌
- 工单源、agent 引擎、通知与聊天通道均为 stdio JSON lines 插件，可替换

## 适用场景

- 希望 issue 自动变成经过审查的 PR 的 GitHub 团队
- 需要对高风险变更（迁移/密钥/部署配置）强制人工审批的研发流程
- 需要审计日志、成本预算与失控防护的自托管 agent 运维

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L24: **tasklane** is a self-hosted pipeline that turns GitHub issues into reviewed pull requests with an AI coding agent
> L26: It is the orchestration layer around an agent, not another agent: a durable job queue, deterministic risk rules, ap
> L119: |Agent engine|Claude through the Claude Code CLI (API key or subscription token), or **any command-line coding age

## 星数曲线

```mermaid
xychart-beta
    title "kunci115/tasklane 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `307e8c2bceeb` · [字段定义](../../DATASET.md)*
