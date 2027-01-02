# coddy-project/coddy-agent

⭐ 239 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/coddy-project/coddy-agent) · [官网](https://coddy.dev) · 组织维护

**单静态 Go 二进制的通用 agent 运行环境，多入口接入**

Coddy 是一个打包为单一静态 Go 二进制的通用 agent：同一 agent 核心通过桌面应用、终端 TUI、编辑器 ACP 服务、OpenAI 兼容 HTTP API 与内嵌 Web UI、Telegram 网关、cron 调度器和 swarm 中继等多个入口访问，会话共享于 ~/.coddy。内置 ReAct 循环、文件系统与 shell 工具、MCP、规则、技能、子 agent、hooks、后台任务、长期记忆与上下文压缩。无运行时依赖，可在 scratch 与 distroless 只读根文件系统镜像中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一静态 Go 二进制，覆盖桌面/TUI/编辑器/HTTP API/Telegram 等入口且共享会话
- 支持 MCP、rules、skills、subagents、hooks、后台任务与上下文压缩
- 提供 OpenAI 兼容 API 端点与内嵌 Web UI、Prometheus 指标导出
- cron 调度器与 swarm 中继支持多节点与定时任务

## 适用场景

- 在终端、编辑器或浏览器中与同一个 agent 会话协作
- 通过 Telegram 机器人与按用户隔离的会话使用 agent
- 用 cron 定时任务驱动 agent 自动执行会话
- 管理多台节点组成的服务器集群上的 agent 实例

## 场景标签

`多智能体` `Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A general-purpose agent in one static Go binary.
> L19: Coddy is a **harness**: the same agent core is reachable from the desktop app with `coddy desktop`, from a terminal
> L48: `coddy -t` checks the file and `coddy --dry-run` probes what it points at. Anthropic, NeuralDeep, ChatGPT sign-in t

## 星数曲线

```mermaid
xychart-beta
    title "coddy-project/coddy-agent 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 215 --> 239
    line [217, 218, 221, 222, 223, 222, 223, 224, 225, 226, 227, 228, 229, 230, 231, 232, 234, 237, 237]
```

2026-12-04 217 → 2027-01-02 237（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f264074a2254` · [字段定义](../../DATASET.md)*
