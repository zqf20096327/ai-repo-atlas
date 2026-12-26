# marcusquinn/aidevops

⭐ 490 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**跨 AI 编码工具的 DevOps 运行层：帮开发者端到端交付任务**

aidevops.sh 是一个开源（MIT）的 AI DevOps 框架与多运行层，包含 17 个主 agent、2,350+ 子 agent、3,150+ 辅助脚本和 110+ 斜杠命令，以原生 OpenCode 插件形式交付，并为 Claude Code、Codex CLI、Gemini CLI 等 10+ 编码工具提供集成。机制上按需加载领域指南与 MCP 服务器以节省 token，按 simple/standard/thinking 分层路由任务，在隔离的 Git worktree 中运行交互与自治 worker，任务与记忆存于仓库。通过 brew、源码安装，需配合用户已有的模型订阅或 API key。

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

- 17 个主 agent、2,350+ 子 agent、110+ 斜杠命令的多 harness 运行层
- 按需加载指南与 MCP 服务器、任务分层路由以降低 token 消耗
- Git worktree 隔离运行交互会话与自治 worker，保护主分支
- 多 provider 账户池在触发限流时自动轮换

## 适用场景

- 让 AI 编码助手跨多个工具共享任务、记忆与工作流
- 用无人值守 worker 按计划处理打标签的 issue
- 把 AI 辅助开发延伸到基础设施、安全、SEO 等领域

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L6: framework and multi-harness operating layer — shipping a native
> L79: provider. aidevops is a portable operating layer you can run across harnesses,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d3d084f8b78a` · [字段定义](../../DATASET.md)*
