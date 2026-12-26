# fegone/claude-code-delegate-local

⭐ 23 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/fegone/claude-code-delegate-local) · 个人维护

**让 Claude Code 编排会话把子代理任务派发到本地/云端模型的 MCP server**

一个面向 Claude Code 的 MCP server：保持 Claude Code 作为编排器，把单个子任务通过 HTTP 网关（Bifrost 或 LiteLLM）派发给本地或云端模型，或提交给 Codex CLI、Antigravity CLI、DeepSeek Harness 等独立作业。功能包括 Markdown 代理定义的文件工具与可选 shell 执行、同步批量运行、后台 CLI 作业监视、后端健康检查与代理发现。通过环境变量配置网关、模型别名、并发/超时/配额等参数。要求 Python 3.11+、uv 与 Claude Code，以源码检出方式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 把 Claude Code 子代理任务委托给 LiteLLM/Bifrost 网关背后的本地或云端模型
- 支持同步批量派发（delegate_batch）与后台 CLI 作业监视
- 暴露 delegate_to_local_agent、local_backend_status 等工具，可做健康检查与代理发现
- Codex/Antigravity/DeepSeek Harness 作业的并发、队列、配额与超时均可配置

## 适用场景

- 在保留 Claude Code 编排会话的同时把部分子任务跑在本地模型上
- 通过 Bifrost/LiteLLM 网关统一接入多个模型后端
- 批量并行运行 Markdown 代理任务并按顺序收集结果
- 以受控并发与配额管理 Codex CLI 作业队列

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: `delegate-local` is an MCP server for Claude Code. Keep Claude Code as the orchestrator and send individual tasks t
> L15: - Run Markdown agents with file tools and optional shell execution through an HTTP backend.
> L137: |Tool|Purpose|

## 星数曲线

```mermaid
xychart-beta
    title "fegone/claude-code-delegate-local 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-10", "2026-12-23", "2026-12-26"]
    y-axis "stars" 18 --> 24
    line [19, 20, 22, 23, 23]
```

2026-11-27 19 → 2026-12-26 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6a1f1b236eaf` · [字段定义](../../DATASET.md)*
