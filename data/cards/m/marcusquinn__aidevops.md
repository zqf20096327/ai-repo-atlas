# marcusquinn/aidevops

⭐ 490 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**面向 AI 编码用户的多 harness DevOps 运行层框架**

aidevops.sh 是一个开源 AI DevOps 框架与多 harness 操作层：提供 17 个主 agent、2,350+ 子 agent、3,150+ 辅助脚本与 110+ 斜杠命令，作为共享操作层运行于 OpenCode、Claude Code、Codex CLI、Gemini CLI 等多个 AI 编码 harness 之上。机制包括按需加载领域指南与 MCP 服务器、simple/standard/thinking 三档模型路由、Git worktree 隔离并行任务、仓库内任务与跨会话记忆、秘密隔离与 Pulse 无人值守调度。MIT 许可，通过 brew、npm 或源码安装，自带 aidevops CLI。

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
- 按需加载 MCP 服务器与领域指南，分 simple/standard/thinking 三档路由模型调用
- Git worktree 隔离交互会话与无头 worker，保护主分支
- Pulse 每 2 分钟调度无人值守 worker、例行任务与断路器

## 适用场景

- 在多个 AI 编码客户端间复用同一套工作流与守则配置
- 让 agent 在隔离 worktree 中并行处理 issue 而不污染主分支
- 通过多账号池轮换降低 API 限流与 token 开销
- 用 /full-loop 把改动走完验证、评审到合并发布的完整流程

## 场景标签

`编码 Agent` `Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L6: framework and multi-harness operating layer — shipping a native
> L79: provider. aidevops is a portable operating layer you can run across harnesses,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d2a764e8aa6e` · [字段定义](../../DATASET.md)*
