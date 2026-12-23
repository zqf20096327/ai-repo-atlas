# marcusquinn/aidevops

⭐ 490 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**面向开发者的 AI DevOps 框架：跨多种 AI 编码工具的统一运行层**

aidevops.sh 是一个开源 AI DevOps 框架与多 harness 操作层，提供 17 个主 agent、2,350+ 子 agent、3,150+ 辅助脚本和 110+ 斜杠命令。以 OpenCode 原生插件为核心，同时为 Claude Code、Codex CLI、Gemini CLI 等编码工具提供集成。机制上按需加载领域指南与 MCP 服务、provider 分层路由降低 token 消耗、Git worktree 隔离并行任务、密钥不进入聊天日志。MIT 许可，通过 Homebrew 或源码安装。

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
- 跨 10+ AI 编码 harness 的共享操作层，自动检测已装 harness 并注册
- 按需加载 MCP 与领域指南、模型分层路由以降低 token 消耗
- Git worktree 隔离并行会话，主分支保持只读镜像

## 适用场景

- 在多个 AI 编码工具之间保持一致的工作流与项目约定
- 让任务、计划与跨会话记忆保存在仓库中而非聊天记录
- 通过后台 worker 与定时例程无人值守地推进 issue
- 控制 AI 编码的 token 开销与工具上下文膨胀

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L7: OpenCode plugin alongside first-class integrations for
> L84: |**Harness lock-in**|Rules, prompts, and hooks belong to one client and break when you switch tools|Shared operatin

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 468 --> 492
    line [470, 471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 489, 490]
```

2026-11-24 470 → 2026-12-23 490（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `6b9f3ea5fe0a` · [字段定义](../../DATASET.md)*
