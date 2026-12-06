# atrislabs/atris

⭐ 72 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/atrislabs/atris) · [官网](https://atris.ai) · 组织维护

**给 AI agent 团队提供共享记忆与工作区的 CLI 工具**

atris 是一个面向 AI agent 工作的命令行工具：把任意代码仓库转换为 agent 可操作的 workspace，通过仓库内的纯文本文件（MAP.md、wiki、日志、任务）为 Claude Code、Codex、Cursor 等 agent 提供跨会话的共享项目记忆，并以 git 审查方式管理。核心机制是 plan→do→review 循环、带验证命令的任务系统、双引擎交叉审查与自落地的分支/PR 流程。npm 全局安装，需 Node.js 18+（任务功能需 22+）；云 workspace、集成与 Atris 2 聊天 CLI 需额外 setup 或使用托管云。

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

- 以仓库内纯文本文件（MAP.md/wiki/logs/task）实现多 agent 共享项目记忆
- plan→do→review 循环与任务验证命令，未过检查不落地
- 成员（member）系统：run/wake/sleep 调度多 agent 拉取任务，双引擎交叉审查
- atris aeo scan 检测 answer engines 对站点的可读取性并生成 llms.txt

## 适用场景

- 为团队代码仓库建立多 agent 可共享的持久记忆
- 让多个 agent 在同一仓库认领并完成带验证的任务
- 检查 ChatGPT/Claude/Perplexity 等能否读取自己网站内容

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Under the hood it is an operating system for AI work. It turns any repo into a workspace an agent can actually opera
> L19: Atris gives Claude Code, Codex, Cursor and any other agent a memory that lasts across sessions. The memory is plain
> L109: Core loop: `plan` -> `do` -> `review`

## 星数曲线

```mermaid
xychart-beta
    title "atrislabs/atris 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-12-03", "2026-12-06"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-11-06 71 → 2026-12-06 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b6563326451d` · [字段定义](../../DATASET.md)*
