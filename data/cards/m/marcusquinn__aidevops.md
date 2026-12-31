# marcusquinn/aidevops

⭐ 492 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**面向开发者的多 harness AI DevOps 框架与操作层**

aidevops.sh 是一个 MIT 许可的开源 AI DevOps 框架，定位为跨多个 AI 编码 harness 的可移植操作层：内置 OpenCode 原生插件，并为 Google Antigravity、Claude Code、Codex CLI、Grok Build、Gemini CLI 等 10+ 运行时提供集成。机制上以 Build+ 协调器按需加载领域指南与 MCP 服务器，任务在隔离 Git worktree 中运行，任务/计划/知识以仓库文件形式持久化，并提供 Pulse 监督、无头 worker、多账号 OAuth 轮换与密钥管理。需用户自备模型订阅、API key 或本地模型。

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

- 17 个主 agent、2,350+ 子 agent、110+ 斜杠命令的框架规模
- 跨 OpenCode、Claude Code、Codex CLI 等 10+ harness 的共享操作层
- simple/standard/thinking 分层路由以降低 token 消耗
- Git worktree 隔离与仓库内 TODO.md/知识库的跨会话记忆

## 适用场景

- 在多个 AI 编码工具之间保持统一的工作流与任务管理
- 让 agent 在隔离 worktree 中并行工作且不污染主分支
- 按需加载 MCP 与领域指南以控制 token 成本
- 配置多账号池在限速时自动轮换

## 场景标签

`工作流自动化` `代码审查` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L6: framework and multi-harness operating layer — shipping a native
> L79: provider. aidevops is a portable operating layer you can run across harnesses,

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 476 --> 493
    line [477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 489, 490, 491, 492]
```

2026-12-02 477 → 2026-12-31 492（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7d7adeceff21` · [字段定义](../../DATASET.md)*
