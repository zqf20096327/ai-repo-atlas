# atrislabs/atris

⭐ 72 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/atrislabs/atris) · [官网](https://atris.ai) · 组织维护

**把仓库变成 agent 工作区的 CLI：给 agent 团队提供共享记忆与验证流程**

atris 是一个 npm 安装的 CLI 工具，将任意仓库转化为 agent 可操作的工作区：以纯文本文件（MAP.md、wiki、日志、任务）形式实现跨会话的项目记忆，供 Claude Code、Codex、Cursor 等编码 agent 读取，多个 agent 与人共享同一份记忆并经 git 审查。核心是 plan→do→review 循环、任务验证与证据（proof）机制，member 任务需通过测试并由另一个引擎复查后才可落地。附带 aeo scan 网站可读性检查、ax 聊天 CLI、AgentXP 游戏化任务与商业 owner 工作区管理。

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

- 以仓库内纯文本文件实现跨会话、git 审查的项目记忆
- plan→do→review 循环，任务以测试通过为验证标准
- member 引擎执行后由另一引擎复查，三次失败即停止等待人
- aeo scan 检查 ChatGPT/Claude/Perplexity 等答案引擎对站点的可读性并生成 llms.txt

## 适用场景

- 给多个编码 agent 提供共享的项目上下文与任务队列
- 让 agent 只完成有测试验证的任务并出具工作凭证
- 检查并优化网站在答案引擎中的可读性
- 为团队或业务建立共享的 agent 工作区与运营流程

## 场景标签

`Agent 记忆` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Under the hood it is an operating system for AI work. It turns any repo into a workspace an agent can actually opera
> L19: Atris gives Claude Code, Codex, Cursor and any other agent a memory that lasts across sessions. The memory is plain
> L111: Integrates with any agent.

## 星数曲线

```mermaid
xychart-beta
    title "atrislabs/atris 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-03", "2026-12-11"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-11-12 71 → 2026-12-11 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6e43f09813f3` · [字段定义](../../DATASET.md)*
