# marcusquinn/aidevops

⭐ 488 · Shell · MIT · 推送 2026-12-20 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**给 AI 编码助手提供 DevOps 工作流的框架与运行层**

aidevops.sh 是一个 MIT 许可的开源 AI DevOps 框架，作为多 harness 的共享操作层，提供 OpenCode 原生插件及对 Claude Code、Codex CLI、Gemini CLI 等 10+ AI 编码工具的集成。机制上按需加载领域指南与 MCP 服务器、simple/standard/thinking 分层路由以控制 token 开销、为交互会话与无头 worker 提供 Git worktree 隔离、任务与记忆存放在仓库内、以确定性 hooks 强制 worktree 隔离与密钥卫生。包含 17 个主 agent、2350+ 子 agent、3150+ 辅助脚本与 110+ 斜杠命令。需自带模型订阅、API key 或本地模型。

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

- 跨 OpenCode、Claude Code、Codex CLI、Gemini CLI 等 10+ harness 的共享操作层
- 分层模型路由（simple/standard/thinking）与按需加载 MCP 以节省 token
- Git worktree 隔离并行会话，主分支保持只读镜像
- Pulse 每 2 分钟调度无头 worker 与定时例程

## 适用场景

- 在多个 AI 编码工具间保持统一的工作流与任务记忆
- 让后台 worker 自动处理带标签的 issue 并做无人值守监督
- 控制 AI 编码过程中的 token 消耗与工具上下文开销

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L6: framework and multi-harness operating layer — shipping a native
> L79: provider. aidevops is a portable operating layer you can run across harnesses,

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 468 --> 489
    line [469, 470, 471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 488]
```

2026-11-22 469 → 2026-12-21 488（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `8d7ee5c3ddaa` · [字段定义](../../DATASET.md)*
