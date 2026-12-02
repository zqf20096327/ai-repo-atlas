# tashfeenahmed/scallopbot

⭐ 62 · TypeScript · MIT · 推送 2026-11-17 · [GitHub](https://github.com/tashfeenahmed/scallopbot) · [官网](https://scallopbot.com) · 个人维护

**自托管个人 AI 助手，提供睡眠式记忆整合与 MCP 双向记忆**

运行在用户自己服务器上的个人 AI agent，单 Node.js 进程运行，消息来自 Telegram、Web 仪表盘、CLI 及可配置的 Discord/Slack/WhatsApp/Signal/Matrix 通道。核心是生物启发的认知层：记忆随时间融合、关联与遗忘，后台 gardener 按分钟/72 分钟/夜间三个时钟运行衰减、审计与梦境周期（NREM 整合与 REM 探索）；召回混合 BM25、嵌入与可选 LLM 重排。按成本路由请求并设日/月预算，自带 fresh-context 审查器复核改动。兼容 OpenClaw 技能生态，并将自身记忆经 MCP 暴露给 Claude Code、Codex 等客户端。需 Node.js 24+，自报日均模型花费 $0.05–0.10。目前处于维护模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 睡眠式记忆整合：夜间梦境周期做记忆合并与关联发现
- MCP 双向：消费任意 MCP 服务器，并将自身记忆作为 MCP 服务器暴露
- 成本感知路由：每请求按 token 计价，7 个 LLM 提供商故障转移，日/月预算控制
- 提供 Telegram、Web 仪表盘（PWA）、CLI 等多通道接入

## 适用场景

- 在自己的服务器上部署一个带长期记忆的个人助手
- 通过 MCP 让编辑器或其他客户端共享同一个记忆库
- 为 agent 记忆系统研究提供参考实现与基准（ScallopBench）

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: ScallopBot is a personal AI agent that runs on your own server. Open-source agents like OpenClaw are good at tool o
> L33:  💬 Your channels Telegram, a web dashboard (installable as an app) and a CLI, plus Discord, Slack, WhatsApp, Signal

## 星数曲线

```mermaid
xychart-beta
    title "tashfeenahmed/scallopbot 星数(近 10 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02"]
    y-axis "stars" 52 --> 63
    line [54, 55, 53, 56, 55, 58, 59, 61, 62, 62]
```

2026-10-30 54 → 2026-12-02 62（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3fbc105bade4` · [字段定义](../../DATASET.md)*
