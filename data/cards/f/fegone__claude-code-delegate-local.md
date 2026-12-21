# fegone/claude-code-delegate-local

⭐ 22 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/fegone/claude-code-delegate-local) · 个人维护

**让 Claude Code 把子任务委派给本地模型或其他后端的 MCP 服务器**

一个面向 Claude Code 的 MCP 服务器：保持 Claude Code 作为编排器，将单个任务委派到本地模型、云 API、Codex CLI、Google Antigravity CLI 或 DeepSeek Harness 启动器。支持以 Markdown 定义 agent，经 HTTP 后端运行并带文件工具与可选 shell 执行；提供同步批量执行、CLI 后台作业与 watcher、后端健康检查与 agent 发现。通过 Bifrost 或 LiteLLM 网关接入，需 Python 3.11+、uv 与 Claude Code，并可在注册时配置大量环境变量（并发、超时、配额、日志等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保持 Claude Code 编排会话的同时将任务委派到本地或云后端
- Markdown agent 定义，支持文件工具与可选 shell 执行
- Bifrost 与 LiteLLM 双网关选择及健康检查工具
- 暴露 9 个以上工具：同步委派、批量并行、Codex/Antigravity 作业提交与轮询

## 适用场景

- 在本地模型上运行 Claude Code 的部分子任务
- 批量并行执行多个 Markdown agent 任务
- 通过配额与并发限制管理 Codex CLI 作业

## 场景标签

`模型网关` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: `delegate-local` is an MCP server for Claude Code. Keep Claude Code as the orchestrator and send individual tasks t
> L15: - Run Markdown agents with file tools and optional shell execution through an HTTP backend.
> L133: |`delegate_to_local_agent`|Run a Markdown agent on the configured backend and wait for the result.|

## 星数曲线

```mermaid
xychart-beta
    title "fegone/claude-code-delegate-local 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-10", "2026-12-21"]
    y-axis "stars" 18 --> 23
    line [19, 20, 22, 22]
```

2026-11-22 19 → 2026-12-21 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ddcdc5643d21` · [字段定义](../../DATASET.md)*
