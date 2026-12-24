# fegone/claude-code-delegate-local

⭐ 23 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/fegone/claude-code-delegate-local) · 个人维护

**MCP server：把 Claude Code 子任务委派给本地模型或云端 API 执行**

以 MCP server 形式接入 Claude Code，保持 Claude Code 作为编排者，将单个任务分派到本地模型、云 API、Codex CLI、Google Antigravity CLI 或 DeepSeek Harness 启动器执行。通过 Bifrost 或 LiteLLM 网关路由请求，支持 Anthropic/OpenAI 两种消息格式、后端健康检查、Markdown agent 的同步批量运行与后台 CLI 作业、并行槽位与轮次预算控制、日志轮转等。要求 Python 3.11+、uv 与 Claude Code。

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

- 保持 Claude Code 编排会话，子任务可委派到本地模型或云端
- 支持 Bifrost 与 LiteLLM 双网关，兼容 Anthropic/OpenAI 消息格式
- 提供同步批量运行与后台 CLI 作业两种执行模式，含健康检查与后端状态查询
- 提供并行槽位、轮次预算、超时、日志轮转等运行控制配置

## 适用场景

- 在 Claude Code 中把部分子任务路由到本地模型以使用本地算力
- 通过网关把 agent 任务分发到 DeepSeek 或 OpenAI 兼容后端
- 以批量方式并行运行多个 Markdown agent 任务
- 统一管理 Codex CLI 等后台作业的并发与配额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: `delegate-local` is an MCP server for Claude Code. Keep Claude Code as the orchestrator and send individual tasks t
> L15: - Run Markdown agents with file tools and optional shell execution through an HTTP backend.

## 星数曲线

```mermaid
xychart-beta
    title "fegone/claude-code-delegate-local 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-10", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18 --> 24
    line [19, 20, 22, 23, 23]
```

2026-11-25 19 → 2026-12-24 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5b03f4787d4b` · [字段定义](../../DATASET.md)*
