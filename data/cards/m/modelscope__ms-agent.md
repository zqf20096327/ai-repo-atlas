# modelscope/ms-agent

⭐ 4,454 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/modelscope/ms-agent) · [官网](https://ms-agent-en.readthedocs.io) · 组织维护 · 中文 README

**面向开发者的复杂长任务 agent 执行框架**

MS-Agent 是一个模块化、可扩展的开源 agent 框架，用于构建执行复杂长时任务的 agent：通过 harness 管理规划、上下文、权限与执行反馈，并提供项目记忆与自主调度。CLI、TUI、WebUI 共享同一 Python SDK 运行时，支持 MCP 工具接入、技能系统、上下文压缩与跨会话记忆。由 ModelScope 团队维护，发布于 PyPI 与 Docker，并提供 DeepResearch、金融研究（FinResearch）、代码生成等应用工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI/TUI/WebUI 共享同一 SDK，可跨终端与浏览器复用 agent 逻辑
- 多层上下文与记忆架构：会话历史、模型上下文、跨会话记忆解耦，支持自动压缩
- 兼容 Claude Code、Codex、OpenClaw 等格式的社区插件，经 Agent Hub 跨框架迁移
- 支持 MCP、Cron 调度、分层权限审批与凭证加密

## 适用场景

- 构建执行长时复杂任务的个人生产力 assistant
- 运行深度研究（DeepResearch/FinResearch）生成研究报告并导出多种格式
- 接入 MCP 工具做 agent 对话与代码生成任务
- 将技能与记忆在多个 agent 框架间迁移同步

## 场景标签

`Agent 框架` `代码生成` `金融量化` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L17: **MS-Agent is a modular, extensible open-source agent framework built for complex, long-running tasks.** Combine mo
> L19: A shared Python SDK handles execution and management for the **CLI, TUI, and WebUI**, so you can reuse agent logic 

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/ms-agent 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4436 --> 4454
    line [4437, 4438, 4440, 4441, 4442, 4443, 4444, 4445, 4443, 4444, 4446, 4448, 4447, 4448, 4450, 4452, 4453, 4453]
```

2026-12-03 4,437 → 2027-01-02 4,453（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3e22dfe2343c` · [字段定义](../../DATASET.md)*
