# gptme/gptme-agent-template

⭐ 59 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gptme/gptme-agent-template) · [官网](https://gptme.org) · 组织维护

**基于 gptme 创建持久化自主 Agent 的工作区模板**

以 git 仓库作为 Agent 的工作区与“大脑”，用 ABOUT/SOUL/ARCHITECTURE 等文件承载身份、记忆、任务与日志，通过 gptme-agent CLI 从模板创建、用 doctor 做健康检查，支持 systemd/launchd 定时自主运行，内置 CASCADE 工作流、双队列与 GREEN/YELLOW/RED 安全分级。依赖 gptme、python3、pipx、uv 等工具；harness 与工作区分层，Claude Code 为随附的替代运行时。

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

- git 仓库承载身份、记忆、任务、journal 与 lessons，可多运行时复用
- gptme-agent create/doctor CLI 创建并检查工作区
- 支持 systemd/launchd 定时自主运行与 tmux 循环
- CASCADE 工作流与 GREEN/YELLOW/RED 安全分级

## 适用场景

- 为 gptme fork 出一个有独立身份的持久化 Agent
- 让 Agent 按计划表在本地定时自主执行任务
- 用同一工作区在 gptme 与 Claude Code 间切换运行

## 场景标签

`工作流自动化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: > This is a template for a gptme-based agent. See the agents documentation for more information about gptme agents a
> L14: This git repository is the brain of gptme-agent. It is a workspace of their thoughts and ideas.
> L159: |**Harness / runtime**|Agent loop, tools, context loading, permissions|gptme, Claude Code, Codex, Grok Build|

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme-agent-template 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-24"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-11-25 58 → 2026-12-24 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `3c49a729312c` · [字段定义](../../DATASET.md)*
