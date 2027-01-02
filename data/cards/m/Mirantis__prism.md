# Mirantis/prism

⭐ 41 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Mirantis/prism) · [官网](https://mirantis.github.io/prism) · 组织维护

**自托管 AI agent：对话结束后继续记忆、定时任务并执行工作**

Mirantis 开源的企业自托管 AI agent：在对话结束后持续工作，具备长期记忆、自然语言/cron 定时任务、心跳巡检与 Webhook 触发，能编辑文件、运行 shell 命令、调用 Claude Code/Codex 等编码 agent。接入面覆盖 Web UI、终端 UI、Slack、Teams 及支持 Agent Client Protocol 的编辑器。agent 身份由 Soul/Memory/Vision 等七份 markdown 文档定义，带工具风险门控与锁定模式；默认模型为 Claude，可配置其他 provider，支持 MCP 工具与开放的 Agent Skills 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 目标持久化与定时任务/心跳巡检，重启后继续完成工作
- 通过 Slack、Teams、Web、终端、编辑器多入口触达
- 支持 MCP 工具服务器与开放 Agent Skills/Plugins 格式
- 工具风险门控、锁定模式及 Langfuse/OpenTelemetry 观测

## 适用场景

- 团队在 Slack 或 Teams 里直接给 agent 派发并跟踪任务
- 设置定时巡检，让 agent 发现异常后主动推送消息
- 把编码任务交给 agent 执行到完成，期间可接管控制

## 场景标签

`AI 助手` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Prism Agent is an enterprise-ready AI agent that keeps working after the
> L88: - **Goals** — set a background goal with `/goal` and the
> L110: - **Coding agents** — hand coding tasks to Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "Mirantis/prism 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-16", "2027-01-02"]
    y-axis "stars" 35 --> 42
    line [36, 37, 38, 39, 41, 41]
```

2026-12-04 36 → 2027-01-02 41（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7fee0d3346c9` · [字段定义](../../DATASET.md)*
