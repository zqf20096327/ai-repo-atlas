# marcusquinn/aidevops

⭐ 488 · Shell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**为 AI 编码 harness 提供 DevOps 运行层：跨工具编排 agent 工作流**

开源的 AI DevOps 框架与多 harness 运行层：内置 OpenCode 原生插件，并为 Claude Code、Codex CLI、Gemini CLI、Cursor 等多个 AI 编码工具提供集成，覆盖从意图到验证结果的开发、基础设施、安全、营销等域工作。关键机制包括按需加载领域指南与 MCP 服务器以节省 token、多 provider 账户池轮换、Git worktree 隔离并行会话、仓库内持久化任务与跨会话记忆、确定性 hook 强制密钥卫生与分支保护，以及 Pulse 定时调度无头 worker。MIT 许可，通过 Homebrew 或源码安装。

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

- 17 个主 agent、2,350+ 子 agent、3,150+ 辅助脚本、110+ 斜杠命令
- provider 中立的 simple/standard/thinking 分层路由与多账户 OAuth 轮换
- Git worktree 隔离与主分支只读保护，任务/知识/记忆持久化在仓库内
- Pulse 每 2 分钟调度无头 worker，支持断路器与跨会话消息

## 适用场景

- 在同一套工作流下跨多个 AI 编码工具管理项目
- 让 agent 在后台自动处理 issue 并监督执行
- 降低多 agent 工作流的 token 消耗
- 团队在 GitHub/GitLab 上协作维护 AI 辅助开发流程

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L7: OpenCode plugin alongside first-class integrations for
> L84: |**Harness lock-in**|Rules, prompts, and hooks belong to one client and break when you switch tools|Shared operatin

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 466 --> 490
    line [468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 488]
```

2026-11-20 468 → 2026-12-19 488（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0dc4965e3b7e` · [字段定义](../../DATASET.md)*
