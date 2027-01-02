# gptme/gptme-agent-template

⭐ 60 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gptme/gptme-agent-template) · [官网](https://gptme.org) · 组织维护

**为 gptme 创建持久化自主 Agent 的工作区模板**

基于 gptme 的 Agent 工作区模板：一个 git 仓库承载 Agent 的身份、记忆、任务、日志与经验教训（lessons），通过 fork 或 gptme-agent create 命令生成新 Agent。设计上将工作区与运行时分离，同一工作区可由 gptme 或 Claude Code 驱动；支持通过 systemd/launchd 定时自主运行，提供 doctor 健康检查命令验证配置。依赖 git、Python 3.11.5+、pipx、uv 与 gptme 框架，需配置模型提供商后方可运行。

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

- 工作区与运行时分层：身份/记忆/lessons 存于版本控制仓库
- 同时支持 gptme（原生）与 Claude Code（附带启动器）两种后端
- gptme-agent doctor 健康检查与 --fix 自动修复
- 支持 systemd/launchd 定时自主运行与 tmux 回退方案

## 适用场景

- 为 gptme 框架快速创建有持久记忆的自主 Agent
- 让同一 Agent 身份在不同运行时（gptme/Claude Code）间切换
- 在 Linux/macOS 主机上以服务方式定时运行自主 Agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: > This is a template for a gptme-based agent. See the agents documentation for more information about gptme agents a
> L150: **Your agent is the workspace, not the harness.** Identity, memory, tasks,
> L159: |**Harness / runtime**|Agent loop, tools, context loading, permissions|gptme, Claude Code, Codex, Grok Build|

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme-agent-template 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-25", "2027-01-02"]
    y-axis "stars" 57 --> 61
    line [58, 59, 60, 60]
```

2026-12-04 58 → 2027-01-02 60（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `57325ffb8885` · [字段定义](../../DATASET.md)*
