# coddy-project/coddy-agent

⭐ 221 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/coddy-project/coddy-agent) · [官网](https://coddy.dev) · 组织维护

**单静态 Go 二进制的通用 agent，多入口共享会话**

Coddy agent 是一个以单个静态 Go 二进制分发的通用 agent harness：同一 agent 核心通过桌面应用、终端 TUI、编辑器 ACP 服务器、内嵌 Web UI 的 OpenAI 兼容 API、Telegram/Pachca 网关、cron 调度器和 swarm relay 供用户访问，所有入口共享 ~/.coddy 下的会话。支持 ReAct 循环、文件系统与 shell 工具、MCP、规则、技能、子 agent、hooks、后台任务、长期记忆、上下文压缩与会话目标监督。可在 scratch/distroless 只读根文件系统容器中运行，无需运行时依赖；面向单台笔记本也面向容器集群。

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

- 同一会话从桌面/TUI/编辑器/浏览器/Telegram/cron 多入口接入
- 内置技能包、子 agent 委派、会话目标判定与只读校验器
- 浏览器扩展控制 Chrome/Yandex/Firefox 标签页（逐站批准）
- 支持 OpenAI、Anthropic、Ollama、llama.cpp、vLLM 等 OpenAI 兼容后端

## 适用场景

- 在终端或编辑器里做代码修改与代码审查
- 用 Telegram 机器人按用户隔离地远程使用同一会话
- 以 cron 定时任务方式运行 agent 会话
- 在容器集群中部署多节点 agent 并通过 swarm relay 管理

## 场景标签

`Agent 框架` `编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A general-purpose agent in one static Go binary.
> L19: Coddy is a **harness**: the same agent core is reachable from the desktop app with `coddy desktop`, from a terminal
> L89: - **Any model**: OpenAI, Anthropic, NeuralDeep, ChatGPT through Codex, the models of a Devin account (Devin), a loc

## 星数曲线

```mermaid
xychart-beta
    title "coddy-project/coddy-agent 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 180 --> 224
    line [183, 200, 203, 204, 205, 206, 208, 209, 213, 214, 215, 216, 217, 218, 221]
```

2026-11-07 183 → 2026-12-07 221（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5410656ce5a7` · [字段定义](../../DATASET.md)*
