# marcusquinn/aidevops

⭐ 490 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**AI DevOps 框架：为开发者跨多种 AI 编码工具提供统一运维层**

aidevops.sh 是一个开源 AI DevOps 框架与多工具操作层，提供 OpenCode 原生插件，并对接 Claude Code、Codex CLI、Gemini CLI 等 10 余种 AI 编码工具。包含 17 个主 agent、2,350+ 子 agent、3,150+ 辅助脚本与 110+ 斜杠命令。核心机制包括：按需加载领域指南与 MCP 服务器以节省 token、按 simple/standard/thinking 分层路由任务、Git worktree 隔离并行会话、任务与记忆存于仓库、密钥不入聊天日志。MIT 许可，需自带模型订阅、API key 或本地模型。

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
- 按需加载指南与 MCP 服务器，simple/standard/thinking 分层路由以降低 token 成本
- Git worktree 隔离交互会话与后台 worker，主分支保持只读镜像
- Pulse 每 2 分钟调度，按 auto-dispatch 标签派发无头 worker

## 适用场景

- 在多个 AI 编码工具间统一管理任务、计划与会话记忆
- 为 AI 辅助开发配置 worktree 隔离、密钥管理与签名发布流程
- 为仓库配置定时自动 worker 与例行任务
- 减少 AI 编码过程中的 token 开销与工具接线时间

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L7: OpenCode plugin alongside first-class integrations for
> L56: - Route work across provider-neutral `simple`, `standard`, and `thinking` tiers

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 470 --> 491
    line [471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 489, 490, 490]
```

2026-11-25 471 → 2026-12-24 490（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `59341e9fcc1f` · [字段定义](../../DATASET.md)*
