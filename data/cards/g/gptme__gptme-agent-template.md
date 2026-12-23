# gptme/gptme-agent-template

⭐ 59 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gptme/gptme-agent-template) · [官网](https://gptme.org) · 组织维护

**基于 gptme 创建持久自主 Agent 的工作区模板**

以 git 仓库为 Agent 持久状态载体的模板：身份、记忆、任务、日志、经验教训、工作流全部版本控制在本仓库内，与运行时（harness）分层解耦。通过 gptme-agent CLI 一键创建工作区并运行 doctor 健康检查；提供 CASCADE 工作流、双队列任务系统与 GREEN/YELLOW/RED 安全分级；可通过 systemd/launchd 定时调度自主运行，支持 gptme 与 Claude Code 两种后端。要求 Python 3.11.5+、git、pipx、uv 等依赖，需配置 API key 或订阅登录后才能运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工作区与运行时分层：身份/记忆/任务持久化于版本控制仓库
- 同一 Agent 支持多运行时：gptme 原生支持，Claude Code 作为替代后端
- systemd/launchd 定时自主运行，含 GREEN/YELLOW/RED 安全分级
- gptme-agent doctor 健康检查与 --fix 自动修复

## 适用场景

- 创建一个有持久记忆与身份的自主 Agent
- 定时让 Agent 自动执行任务并记录会话状态
- 在 gptme 与 Claude Code 之间切换同一 Agent 的运行时

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: > This is a template for a gptme-based agent. See the agents documentation for more information about gptme agents a
> L150: **Your agent is the workspace, not the harness.** Identity, memory, tasks,
> L159: |**Harness / runtime**|Agent loop, tools, context loading, permissions|gptme, Claude Code, Codex, Grok Build|

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme-agent-template 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-12", "2026-12-23"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-11-24 58 → 2026-12-23 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `1a8a641c5cec` · [字段定义](../../DATASET.md)*
