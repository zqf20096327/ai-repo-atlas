# gptme/gptme-agent-template

⭐ 59 · Python · 推送 2026-12-14 · [GitHub](https://github.com/gptme/gptme-agent-template) · [官网](https://gptme.org) · 组织维护

**gptme 持久化自主 agent 工作区模板，fork 即创建专属 agent**

一个用 gptme 构建的 agent 工作区模板仓库：仓库本身充当 agent 的“大脑”，承载身份（ABOUT.md/SOUL.md）、记忆、任务、日志与经验教训，全部经版本控制保存，可被多种运行时（gptme、Claude Code、Codex）操作。提供 gptme-agent create/doctor/install 等 CLI 命令完成创建、健康检查与 systemd/launchd 定时自主运行的部署。要求配置至少一个模型提供方（订阅登录或 API key），否则无法启动。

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

- 工作区与运行时分层：身份/记忆/任务存于 git 仓库，可换 harness 运行
- 同时支持 gptme 与 Claude Code 两种自主运行启动器，共享同一身份文件与上下文
- CASCADE 工作流与 GREEN/YELLOW/RED 安全分级护栏
- gptme-agent doctor 健康检查（22 项通过、可选工具缺失仅告警）

## 适用场景

- fork 模板快速创建一个有独立身份与持久记忆的自主 agent
- 用 systemd/launchd 让 agent 按计划定时自主运行
- 在 gptme 与 Claude Code 之间切换同一 agent 的运行时

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: > This is a template for a gptme-based agent. See the agents documentation for more information about gptme agents a
> L150: **Your agent is the workspace, not the harness.** Identity, memory, tasks,
> L159: |**Harness / runtime**|Agent loop, tools, context loading, permissions|gptme, Claude Code, Codex, Grok Build|

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme-agent-template 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-12", "2026-12-18"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-11-19 58 → 2026-12-18 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8a3e690912d5` · [字段定义](../../DATASET.md)*
