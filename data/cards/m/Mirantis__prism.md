# Mirantis/prism

⭐ 41 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Mirantis/prism) · [官网](https://mirantis.github.io/prism) · 组织维护

**自托管的持久 AI agent：记忆、定时任务、文件与命令操作**

Mirantis 构建并内部使用的自托管 AI agent，在对话结束后继续工作：维护长期记忆、按自然语言或 cron 计划运行任务与心跳检查、编辑文件并执行 shell 命令。接入面包括 Web UI、终端 UI、Slack、Microsoft Teams、编辑器（Agent Client Protocol）。代理身份由 Soul/User/Memory/Vision 等七份 markdown 文档定义，并提供工具风险门控、锁定模式、Langfuse 追踪与 OpenTelemetry 导出。默认使用 Claude 系列模型，均可配置。安装支持脚本、Docker、Helm 与 Mirantis Agent Platform。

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

- 对话结束后持续工作：后台目标、定时任务、心跳检查与 Webhook
- Web/Terminal/Slack/Teams/编辑器多接入面
- 七份 markdown 文档定义代理身份与长期记忆
- 工具风险门控与锁定模式等操作员控制

## 适用场景

- 让团队通过 Slack/Teams 随时调用一个有记忆的助手
- 定时巡检系统或数据并在发现异常时主动推送
- 将编码任务交给 Claude Code 等 agent 并跟进到完成

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Prism Agent is an enterprise-ready AI agent that keeps working after the
> L8: the AI provider your company already uses, acts within the rules you set, and
> L64: docker run -it -p 3003:3003 -v prism-data:/home/node -e AWS_BEARER_TOKEN_BEDROCK ghcr.io/mirantis/prism:latest /bin

## 星数曲线

```mermaid
xychart-beta
    title "Mirantis/prism 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 19 --> 43
    line [21, 24, 25, 33, 36, 37, 38, 39, 41, 41]
```

2026-11-27 21 → 2026-12-17 41（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bd30b6e00461` · [字段定义](../../DATASET.md)*
