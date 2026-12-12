# launchapp-dev/animus-cli

⭐ 39 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/launchapp-dev/animus-cli) · [官网](https://animus-docs.vercel.app/) · 组织维护

**多模型 AI 开发团队编排器：YAML 工作流并行运行 agent**

以 Rust 编写的 CLI 与常驻 daemon，读取 YAML 定义的多 agent 团队，在并行 git worktree 中运行各 agent，通过决策契约（advance/rework/skip/fail）做质量门控，合并后自动创建 PR。模型路由按任务复杂度分配不同模型；支持 cron 调度与 webhook/file_watcher 触发器；核心功能通过 animus-* 插件（provider、subject 后端、workflow_runner、queue）安装，需自备至少一个 AI 编码 CLI（Claude Code/Codex/Gemini CLI 等）。安装脚本当前面向 macOS，Linux/Windows 需用发布包或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 定义 agent 团队，并行 git worktree 隔离执行并自动开 PR
- 决策契约质量门控（advance/rework/skip/fail）与可配置返工次数
- 按复杂度路由到不同模型，cron 调度与 webhook/file_watcher 触发器
- 插件化架构：provider/subject/trigger/transport 独立仓库，支持 cosign 签名校验

## 适用场景

- 独立开发者同时推进多个项目的开发任务
- 为遗留代码库批量补测试、升依赖、修文档
- 用 cron 让 agent 团队按计划自主领取并完成任务队列

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L106: Use Claude, Codex, Gemini, OpenCode, Ollama, or any coding agent you already use.
> L112: The core daemon is the orchestration runtime; providers, subject backends, triggers, transports, web UI, and log s
> L102: Define your agent team in YAML. Animus runs them in parallel git worktrees,

## 星数曲线

```mermaid
xychart-beta
    title "launchapp-dev/animus-cli 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-13 39 → 2026-12-12 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ec787e67c755` · [字段定义](../../DATASET.md)*
