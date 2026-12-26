# marcusquinn/aidevops

⭐ 490 · Shell · MIT · 推送 2026-12-26 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**给 AI 编码工作流提供跨 harness 的 DevOps 运行层**

aidevops 是一个 MIT 许可的开源 AI DevOps 框架与多 harness 操作层，包含 17 个主 agent、2,350+ 子 agent、3,150+ 辅助脚本和 110+ 斜杠命令。它以 OpenCode 原生插件为核心，并适配 Claude Code、Codex CLI、Gemini CLI 等 10+ 编码 harness。机制包括：按需加载领域指南与 MCP 服务器以节省 token、按 simple/standard/thinking 分层路由任务、Git worktree 隔离并行会话、任务与记忆存于仓库内、Pulse 定时调度无人值守 worker。需要用户自备模型订阅、API key 或本地模型。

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

- 17 主 agent、2,350+ 子 agent、110+ 斜杠命令的框架结构
- 跨 OpenCode、Claude Code、Codex CLI、Gemini CLI 等 10+ harness 的共享操作层
- 按需加载 MCP 与领域指南、按任务分层路由模型以节省 token
- Git worktree 隔离、Pulse 监督与多里程碑任务的自主 worker

## 适用场景

- 让 AI 编码助手完成从意图到验证结果的完整交付流程
- 在多个 AI 编码工具间保持共享的任务、记忆与规范
- 对仓库定期运行自动 worker 处理带标签的 issue

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L6: framework and multi-harness operating layer — shipping a native
> L54: - Load focused domain guidance and on-demand MCP servers only when a task needs

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 472 --> 491
    line [473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 489, 490, 490]
```

2026-11-27 473 → 2026-12-26 490（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a22e269f20a4` · [字段定义](../../DATASET.md)*
