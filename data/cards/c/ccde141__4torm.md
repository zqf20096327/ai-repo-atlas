# ccde141/4torm

⭐ 10 · TypeScript · MIT · 推送 2026-11-04 · [GitHub](https://github.com/ccde141/4torm) · 个人维护 · 中文 README

**多 agent 协作桌面平台：对话、会议、工作流与定时任务**

以 Electron 桌面应用形式提供的多 agent 协作框架：用户创建持久化 agent，配置模型、提示词、工具与技能后，可在五个工作区中复用——单 agent 会话（含 SubAgent 委派）、临时多 agent 会议、稳定项目席位、依赖/交接式工作流、定时唤醒的自动化任务。通过 Tools、SKILL.md 技能与 MCP 三种方式扩展 agent 能力，agent 可按人请求创建新工具/技能（注册需确认）。需 Node.js 20.19+/22.12+，从源码构建运行，文档站点内置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个工作区共享同一组 agent，切换协作形式而非重建角色
- Tools、SKILL.md 技能与 MCP（stdio/Streamable HTTP/SSE）三种扩展方式
- 定时唤醒 agent 执行周期性检查与汇报
- 内置 OpenAI 兼容端点与 llama.cpp/LM Studio/Ollama/vLLM 本地运行时预设

## 适用场景

- 让多个 agent 以会议形式独立给出意见并讨论问题
- 把稳定项目成员建为席位并积累席位记忆协作
- 用工作流按依赖或交接路径分配 agent 工作
- 定时唤醒 agent 做周期性检查、整理与报告

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: 4torm is a multi-agent collaboration framework. It lets you create persistent agents that can hold independent conv
> L34: ## Tools, Skills, and MCP
> L96: 1. Add a model provider, choose its actual provider type, and enable one or more models.

## 星数曲线

```mermaid
xychart-beta
    title "ccde141/4torm 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `df45127a64ea` · [字段定义](../../DATASET.md)*
