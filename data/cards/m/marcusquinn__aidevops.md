# marcusquinn/aidevops

⭐ 488 · Shell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**面向开发者的跨 harness AI DevOps 操作层：从意图到已验证交付**

aidevops.sh 是一个开源 AI DevOps 框架与多 harness 操作层，原生提供 OpenCode 插件，并集成 Claude Code、Codex CLI、Gemini CLI 等编码 harness。机制上通过按需加载领域指南与 MCP 服务器控制 token 消耗，按 simple/standard/thinking 分层路由任务，在隔离 Git worktree 中运行交互会话与无人值守 worker，任务、计划与跨会话记忆存于仓库内。MIT 许可，自带模型订阅/API key/本地模型。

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

- 17 个主 agent、2,350+ 子 agent、3,150+ 辅助脚本与 110+ slash 命令
- 按需加载指南与 MCP、多账号 OAuth 轮换以降低 token 成本
- Git worktree 隔离并行会话，主分支保持只读镜像
- Pulse 每 2 分钟调度 headless worker 与定时例程

## 适用场景

- 让 AI agent 完成从代码修改到验证、合并的完整交付流程
- 多 harness 间共享统一的任务、记忆与工作流配置
- 为仓库开启定时无人值守的 issue 自动派工

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L9: Gemini CLI, and 10+ other AI coding harnesses. It carries work from intent to a
> L56: - Route work across provider-neutral `simple`, `standard`, and `thinking` tiers

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 465 --> 490
    line [467, 468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 488]
```

2026-11-19 467 → 2026-12-18 488（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `86aab5301073` · [字段定义](../../DATASET.md)*
