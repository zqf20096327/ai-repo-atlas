# marcusquinn/aidevops

⭐ 490 · Shell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**为开发者提供的跨 AI 编码工具 DevOps 编排框架**

aidevops.sh 是一个开源 AI DevOps 框架与多运行时操作层，以 OpenCode 原生插件形式发行，并适配 Claude Code、Codex CLI、Gemini CLI 等多款 AI 编码工具。核心机制包括：按任务加载领域指南与 MCP 服务、按 simple/standard/thinking 分层路由任务、Git worktree 隔离并行会话、仓库内任务与跨会话记忆持久化、密钥与敏感路径隔离，以及自主后台 worker 与定时例程。通过 npm/Homebrew/源码安装，MIT 许可。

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

- 17 个主 agent、2,350+ 子 agent、110+ 斜杠命令的多 agent 体系
- 跨 10+ AI 编码工具的共享操作层，仓库持有任务与跨会话记忆
- simple/standard/thinking 分层路由以降低 token 消耗
- Git worktree 隔离与 secret 卫生等确定性守卫钩子

## 适用场景

- 在多个 AI 编码工具之间保持统一的工作流与任务状态
- 用后台 worker 与定时例程持续处理仓库任务
- 通过多账户池轮换应对模型服务商速率限制

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: framework and multi-harness operating layer — shipping a native
> L84: |**Harness lock-in**|Rules, prompts, and hooks belong to one client and break when you switch tools|Shared operatin

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 15 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-28"]
    y-axis "stars" 475 --> 491
    line [476, 477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 489, 490, 490]
```

2026-11-29 476 → 2026-12-28 490（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `e15bcc7d39fd` · [字段定义](../../DATASET.md)*
