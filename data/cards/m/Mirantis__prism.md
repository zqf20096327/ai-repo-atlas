# Mirantis/prism

⭐ 41 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Mirantis/prism) · [官网](https://mirantis.github.io/prism) · 组织维护

**自托管企业 AI agent：聊天结束后持续记忆并执行定时任务**

Mirantis 构建并内部使用的自托管 AI agent，围绕持久化运行设计：长期记忆存储、自然语言或 cron 的定时任务、heartbeat 周期检查（默认 8 小时）、goal 跨轮次持续推进、webhook 事件接入。agent 可运行 shell 命令、读写编辑文件，并可将编码任务委托给 Claude Code/Codex/Antigravity CLI 跟进到结束。接入面覆盖 Web UI、终端 UI、Slack、Microsoft Teams 及支持 Agent Client Protocol 的编辑器。限制：computer use 与语音会议需容器镜像，语音功能需 Realtime 凭据。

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

- 跨重启持续运行：记忆、goal 与定时任务（cron 表达式支持）
- heartbeat 定时检查，仅发现新情况时推送
- 工具风险门控按 Agent Guide 策略拦截不安全调用
- 兼容开放 Agent Skills/Agent Plugins 格式与 MCP 工具服务器

## 适用场景

- 让 agent 定时巡检系统/文档并在有新发现时推送到 Slack 或 Teams
- 通过聊天下达后台目标，让 agent 跨多轮自主完成
- 把编码任务委托给 Claude Code/Codex 并由 agent 跟进
- 团队从 Slack、Teams 或终端直接向 agent 下达操作指令

## 场景标签

`Agent 记忆` `AI 助手` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Prism Agent is an enterprise-ready AI agent that keeps working after the
> L88: - **Goals** — set a background goal with `/goal` and the
> L159: ### LLM models

## 星数曲线

```mermaid
xychart-beta
    title "Mirantis/prism 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-21"]
    y-axis "stars" 19 --> 43
    line [21, 24, 25, 33, 36, 37, 38, 39, 41, 41]
```

2026-11-27 21 → 2026-12-21 41（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c64f6f0a1c53` · [字段定义](../../DATASET.md)*
