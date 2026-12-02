# Vinix24/vnx-orchestration

⭐ 62 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Vinix24/vnx-orchestration) · [官网](https://github.com/Vinix24/vnx-orchestration/blob/main/docs/QUICKSTART.md) · 个人维护

**多 AI 编码 agent 编排 CLI：并行构建+模型评审门禁+派发回执**

一个 Python CLI 工具，编排已有的编码 CLI（Claude Code、Codex、Gemini、Kimi）并行构建：编排器将目标拆成小 PR，每个 worker 在独立 git worktree 与分支运行；合并前由第二个模型（默认 Codex 与 DeepSeek）评审 diff 并跑 CI，高风险变更需双方在同一 commit 上通过；每次派发写入只追加回执，记录任务、所用模型与结果。要求 Python 3.11-3.13、git 仓库、gh 登录及已登录的编码 CLI。非 agent SDK，非沙箱，默认人工把关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 第二模型默认评审每次变更，高风险需双方在同一 commit 通过
- 每次派发生成只追加回执（任务、模型、结果）
- 每个 worker 独立 git worktree 与分支，可多任务并行
- 按任务一行配置选择模型，支持 OpenRouter 与 OpenAI 兼容端点

## 适用场景

- 同时运行多个 Claude Code/Codex 会话并行开发
- 合并前让另一家模型检查 AI 写的代码
- 事后向客户或审计方出示 agent 做了什么、用了哪个模型

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: Claude Code and Codex build in parallel on the subscriptions you already pay for. A second model reviews each change
> L17:  Uses the CLIs you already have VNX drives <code>claude</code>, <code>codex</code>, <code>gemini</code> and <code>k
> L86: |**Not an agent SDK**|You don't write agents in Python. VNX runs the coding CLIs you already use.|

## 星数曲线

```mermaid
xychart-beta
    title "Vinix24/vnx-orchestration 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-25", "2026-12-02"]
    y-axis "stars" 61 --> 64
    line [62, 63, 62, 63, 62, 62]
```

2026-10-30 62 → 2026-12-02 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `83771f350e8e` · [字段定义](../../DATASET.md)*
