# gptme/gptme-agent-template

⭐ 58 · Python · 推送 2026-12-01 · [GitHub](https://github.com/gptme/gptme-agent-template) · [官网](https://gptme.org) · 组织维护

**基于 gptme 的持久化自主 Agent 工作区模板**

为 gptme agent 框架提供的工作区模板：以 git 仓库承载 agent 的身份、记忆、任务、日志与课程（lessons），配合 gptme.toml 自动加载上下文。模板内置两个自主运行启动器（gptme 与 Claude Code），可经 systemd/launchd 定时调度自主运行，并提供 CASCADE 工作流、双队列任务与 GREEN/YELLOW/RED 安全分级。运行需 git、Python 3.11.5+、pipx、uv 与 gptme ≥0.32；可用 gptme-agent CLI 从模板创建工作区并用 doctor 做健康检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作区与运行时分层：身份/记忆/课程存于版本控制仓库，gptme 与 Claude Code 为可选 harness
- 两个自带自主运行启动器（gptme 与 Claude Code），支持 systemd/launchd 定时调度
- gptme-agent doctor 工作区健康检查（22 项核心检查）
- CASCADE 工作流与 GREEN/YELLOW/RED 操作安全分级

## 适用场景

- Fork 模板创建一个有持久身份与记忆的个人自主 agent
- 通过 systemd 定时让 agent 周期性自主执行任务
- 用同一份工作区身份文件在 gptme 与 Claude Code 间切换运行

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8: > This is a template for a gptme-based agent. See the agents documentation for more information about gptme agents a
> L150: **Your agent is the workspace, not the harness.** Identity, memory, tasks,
> L159: |**Harness / runtime**|Agent loop, tools, context loading, permissions|gptme, Claude Code, Codex, Grok Build|

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme-agent-template 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-13", "2026-12-03"]
    y-axis "stars" 56 --> 59
    line [57, 58, 58]
```

2026-10-31 57 → 2026-12-03 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ad8e2feef774` · [字段定义](../../DATASET.md)*
