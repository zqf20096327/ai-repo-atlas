# marcusquinn/aidevops

⭐ 493 · Shell · MIT · 推送 2027-01-01 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**给 AI 编码助手提供 DevOps 运行层的框架**

aidevops.sh 是一个开源 AI DevOps 框架与多运行时操作层，提供 OpenCode 原生插件，并为 Claude Code、Codex CLI、Gemini CLI、Grok Build 等 10+ AI 编码 harness 提供集成。它包含 17 个主 agent、2,350+ 子 agent、3,150+ 脚本与 110+ 斜杠命令，通过按需加载 MCP 服务、provider 中立的模型分层路由、Git worktree 隔离、仓库内任务与记忆持久化等机制组织 AI 辅助工作。MIT 许可，通过 Homebrew 或源码安装。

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

- 跨 10+ AI 编码 harness 的共享操作层与 OpenCode 原生插件
- 按需加载领域指南与 MCP 服务以控制 token 消耗
- Git worktree 隔离并行会话，主分支保持只读
- Pulse 定时监督、无人值守 worker 与定时例程

## 适用场景

- 在多个 AI 编码工具间共享任务、记忆与工作流配置
- 让 agent 在隔离 worktree 中并行执行任务并接入 CI 验证
- 为开发/运维/SEO/营销等工作配置统一 agent 体系

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L7: OpenCode plugin alongside first-class integrations for

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 480 --> 494
    line [481, 482, 483, 484, 483, 484, 485, 486, 488, 489, 490, 491, 492, 493, 493]
```

2026-12-04 481 → 2027-01-02 493（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c6bbffb928a9` · [字段定义](../../DATASET.md)*
