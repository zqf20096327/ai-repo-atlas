# modelscope/ms-agent

⭐ 4,448 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/modelscope/ms-agent) · [官网](https://ms-agent-en.readthedocs.io) · 组织维护 · 中文 README

**面向开发者的模块化 agent 框架，用于构建长时复杂任务执行**

MS-Agent 是 ModelScope 团队维护的开源 agent 框架，通过可定制 harness 管理规划、上下文、权限与执行反馈，组合模型、工具、技能与子 agent 完成复杂长时任务。统一 Python SDK 支撑 CLI、TUI 与 WebUI 三种界面，提供多层上下文与跨会话记忆、细粒度执行控制（Hooks、Cron 调度、权限审批）、技能生命周期管理与 Agent Hub 跨框架迁移；附带 DeepResearch、代码生成、金融研究等应用。通过 PyPI 与 Docker 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享 Python SDK 同时支撑 CLI、TUI 与 WebUI
- 多层上下文与持久跨会话记忆（可插拔 mem0/ReMe 适配器）
- 原生复用 Claude Code、Codex、OpenClaw 格式的社区插件，支持 ACP/A2A 协议
- 内置 Agentic Insight（深度研究）、Code Genesis、FinResearch 等应用

## 适用场景

- 构建可长时运行、可中途干预的自动化工作助手
- 搭建多 agent 深度研究或金融研究流水线
- 跨框架迁移与同步 agent 的指令、技能与记忆

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: **MS-Agent is a modular, extensible open-source agent framework built for complex, long-running tasks.** Combine mo
> L19: A shared Python SDK handles execution and management for the **CLI, TUI, and WebUI**, so you can reuse agent logic 
> L129: One shared Python SDK runtime powers the **browser WebUI (`ms-agent ui`), native terminal TUI (`ms-agent`), CLI, a

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/ms-agent 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 4426 --> 4450
    line [4428, 4429, 4430, 4431, 4432, 4434, 4437, 4438, 4440, 4441, 4442, 4443, 4444, 4445, 4443, 4444, 4446, 4448, 4448]
```

2026-11-21 4,428 → 2026-12-20 4,448（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `a0defcfdab48` · [字段定义](../../DATASET.md)*
