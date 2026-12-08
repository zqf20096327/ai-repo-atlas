# Mirantis/prism

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Mirantis/prism) · [官网](https://docs.lenshq.io/prism-agent/) · 组织维护

**企业自托管 AI 助手：对话结束后仍持续记忆与执行任务**

Mirantis 开源的自托管 AI agent，可在对话结束后继续工作：长期记忆、定时任务与心跳检查、文件编辑与命令执行。接入面覆盖 Web UI、终端 UI、Slack、Microsoft Teams 及支持 Agent Client Protocol 的编辑器。Agent 身份由 Soul/Memory/Heartbeat 等 7 份 markdown 文档定义；支持 Skills（Agent Skills 格式）与 MCP 工具插件，工具调用经策略风险门控。默认模型为 Claude Opus 5/Haiku 与 Amazon Titan v2，可配置。提供一键脚本、Docker 与 Mirantis Agent Platform 三种部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话持续工作：目标追踪、cron/自然语言定时任务、心跳检查
- 7 份 markdown 文档定义 agent 身份（Soul/Memory/Agent guide 等）
- 支持 Agent Skills 格式与 MCP 工具服务器插件包
- 工具风险门控与锁定模式；Web/TUI/Slack/Teams 多接入面

## 适用场景

- 给团队配一个能定时巡检并主动汇报的 AI 助手
- 通过 Slack/Teams 在聊天中让 agent 执行文件与命令操作
- 把编码任务委派给 Claude Code/Codex 并跟踪到完成

## 场景标签

`AI 助手` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Prism Agent is an enterprise-ready AI agent that keeps working after the
> L79: - **Goals** — set a background goal with `/goal` and the
> L101: - **Coding agents** — hand coding tasks to Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "Mirantis/prism 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 20 --> 39
    line [21, 24, 25, 33, 36, 37, 38, 38]
```

2026-11-27 21 → 2026-12-08 38（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `452884702a57` · [字段定义](../../DATASET.md)*
