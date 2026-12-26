# CorentinGuerrero/local-ai-team

⭐ 7 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/CorentinGuerrero/local-ai-team) · [官网](https://corentinguerrero.github.io/local-ai-team/) · 个人维护

**本地运行的 AI 编码智能体团队，带可管控的项目记忆**

在本地机器上编排多个 AI 编码智能体协作：一个智能体制定计划，另一个写代码，运行测试，再由不同智能体审查 diff，用户批准计划与结果。支持接入 Claude Code、Codex、GitHub Copilot 或通过 Ollama 使用本地模型。核心机制包括分阶段任务工作流（重启后从当前步骤恢复）、由用户逐条批准的项目经验记忆（可通过 MCP 供自建的 Claude Code/Codex 会话共享）。服务、数据库与记忆均留在本机，接口与文档目前为法语，Node.js 22.13+ 且需至少一个引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 计划/开发/测试/审查分离的任务工作流，重启后可从当前步骤恢复
- 用户批准制的项目记忆，可经 MCP 供 Claude Code 与 Codex 会话共享
- 支持 Claude Code、Codex、GitHub Copilot 及 Ollama 本地模型
- 本地优先：服务、数据库与记忆留在本机，测试容器可无网络运行

## 适用场景

- 在自己的项目仓库中让多个智能体按流程完成一次代码修改
- 让多个编码引擎共享同一份项目记忆
- 在本地环境运行编码智能体并控制每次任务的调用额度

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: You describe a change. One agent plans it, another writes it, your tests run, and a different agent reviews the diff
> L9: It works with the engines you already use: **Claude Code, Codex, GitHub Copilot** or local models with **Ollama**.
> L17: - **A real workflow, not one long chat.** Plan, development, tests, review and corrections are separate steps. A mi

## 星数曲线

```mermaid
xychart-beta
    title "CorentinGuerrero/local-ai-team 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-24 7 → 2026-12-26 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1c19cf6e79f7` · [字段定义](../../DATASET.md)*
