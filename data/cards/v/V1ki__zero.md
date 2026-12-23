# V1ki/zero

⭐ 20 · TypeScript · MIT · 推送 2026-11-17 · [GitHub](https://github.com/V1ki/zero) · 个人维护 · 中文 README

**给开发者的持久化 agent 运行时：工具、记忆、可观测与多渠道接入**

基于 Bun + TypeScript monorepo 的持久化 agent 运行时，包含工具循环、Markdown 记忆与向量检索、日志/指标/追踪持久化、cron 调度、Telegram/Feishu/钉钉等渠道适配器、Web 控制面板及可选 supervisor 心跳守护进程。请求流覆盖会话管理、模型路由（ModelRouter）、shell 执行与安全熔断规则；另提供 worker 工具将编码任务委派给本地 Codex app-server 并记录 token 用量。要求 Bun，默认密钥管理流程依赖 macOS。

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

- 持久化会话、日志、指标、追踪与长期记忆（.zero/ 目录）
- Web/Telegram/Feishu/钉钉多渠道适配与浏览器控制面板
- supervisor 心跳监测与自动重启、熔断与冷却重试机制
- worker 工具委派本地 Codex 执行编码任务并跟踪 token 用量

## 适用场景

- 搭建常驻的个人 AI agent 并通过 Telegram/飞书对话
- 集中管理多个模型提供商与 OAuth 凭据
- 用 cron 式调度让 agent 定时执行任务
- 通过 Web 面板查看会话、日志与运行状态

## 场景标签

`Agent 记忆` `模型网关` `LLM 可观测性` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZeRo OS is a Bun + TypeScript monorepo for running a persistent agent runtime with tools,
> L11: - route requests across configured model providers
> L34: - `packages/model` resolves providers, adapters, auth strategies, and model selection.

## 星数曲线

```mermaid
xychart-beta
    title "V1ki/zero 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-24 20 → 2026-12-23 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d40a107d57a2` · [字段定义](../../DATASET.md)*
