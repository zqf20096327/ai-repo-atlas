# Mirantis/prism

⭐ 41 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Mirantis/prism) · [官网](https://mirantis.github.io/prism) · 组织维护

**自托管企业 AI agent：记忆、定时任务与命令执行，多端触达**

由 Mirantis 构建并内部使用的自托管 AI agent：对话结束后仍持续工作，长期记忆存储可搜索增删，支持自然语言/cron 定时任务、每 8 小时心跳检查、webhook 事件接入；能编辑文件、运行 shell 命令、调用 Claude Code/Codex 等 coding agent、操作网页与桌面（computer use），并加载开放 Agent Skills/Plugins 格式的技能。通过 Web UI、TUI、Slack、Teams、编辑器（ACP）访问。提供工具风险策略门与锁定模式；默认模型为 Claude Opus 5/Haiku/Titan v2，全部可配置；需 Realtime 凭据才可用语音功能。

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

- 跨会话持续运行的目标、定时任务与心跳检查机制
- 七个 markdown 身份文档（Soul/Memory/Agent Guide 等）定义 agent 行为
- Agent Skills/Plugins 开放格式技能与 MCP 工具服务器加载
- 工具风险门策略拦截与 Langfuse/OpenTelemetry 可观测

## 适用场景

- 让 agent 在 Slack/Teams 中接收任务并跨会话完成
- 定时巡检系统并在有新发现时推送通知
- 把编码任务交给 Claude Code/Codex 并跟进到结束

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Prism Agent is an enterprise-ready AI agent that keeps working after the
> L88: - **Goals** — set a background goal with `/goal` and the
> L163: - **Main loop**: Claude Opus 5

## 星数曲线

```mermaid
xychart-beta
    title "Mirantis/prism 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-23"]
    y-axis "stars" 19 --> 43
    line [21, 24, 25, 33, 36, 37, 38, 39, 41, 41]
```

2026-11-27 21 → 2026-12-23 41（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0790ef75c245` · [字段定义](../../DATASET.md)*
