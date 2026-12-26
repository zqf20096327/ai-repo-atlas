# gptme/gptme-agent-template

⭐ 60 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gptme/gptme-agent-template) · [官网](https://gptme.org) · 组织维护

**为 gptme 创建持久化自主 Agent 的工作区模板**

以 git 仓库作为 Agent 的“大脑”：身份、记忆、任务、日志、经验教训与工作流以版本化文件形式存放（ABOUT.md、SOUL.md、gptme.toml），Agent 在其中记录想法与计划。提供 gptme-agent create/doctor/install CLI 流程创建工作区、健康检查并注册为定时服务，支持 systemd/launchd 自主运行。除 gptme 原生支持外，模板也内置 Claude Code 备选运行时与共享系统提示构建脚本，其他运行时需外部适配器。运行需配置模型 provider（订阅登录或 API key）。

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

- Agent 状态全部存于版本控制仓库，可跨运行时迁移
- gptme-agent create/doctor/install 一套 CLI 创建、检查、调度 Agent
- 支持 gptme 与 Claude Code 双运行时，共享同一身份与上下文文件
- 自主运行含 CASCADE 工作流、双队列与 GREEN/YELLOW/RED 安全分级

## 适用场景

- 用模板快速创建一个有持久记忆的自主 Agent
- 在 Linux/macOS 上用 systemd/launchd 定时运行 Agent 任务
- 同一份 Agent 工作区在多个运行时（gptme/Claude Code）间切换

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: > This is a template for a gptme-based agent. See the agents documentation for more information about gptme agents a
> L150: **Your agent is the workspace, not the harness.** Identity, memory, tasks,
> L159: |**Harness / runtime**|Agent loop, tools, context loading, permissions|gptme, Claude Code, Codex, Grok Build|

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme-agent-template 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 57 --> 61
    line [58, 59, 60, 60]
```

2026-11-27 58 → 2026-12-26 60（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `222042f14937` · [字段定义](../../DATASET.md)*
