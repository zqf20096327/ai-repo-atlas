# coddy-project/coddy-agent

⭐ 237 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/coddy-project/coddy-agent) · [官网](https://coddy.dev) · 组织维护

**单文件 Go 通用 Agent：多端接入同一会话**

用 Go 编写为单个静态二进制的通用 Agent，同一 agent 核心通过多入口访问：桌面应用、终端 TUI、面向编辑器的 ACP 服务、兼容 OpenAI 的 HTTP API 与内嵌 Web UI、Telegram/Pachca 网关、cron 调度器、多节点 swarm 中继与远程模式，所有入口共享 ~/.coddy 下的会话。机制覆盖 ReAct 循环、文件系统与 shell 工具、MCP、规则、技能、子代理、钩子、后台任务、长期记忆与上下文压缩。可在 scratch/distroless 镜像、只读根文件系统中运行，无需额外运行时。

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

- 单静态 Go 二进制承载桌面/TUI/ACP/API/网关/调度/swarm 多入口，共享同一会话
- ReAct 循环、MCP、规则、技能、子代理、钩子、后台任务、长期记忆与上下文压缩
- 多种安装途径：安装脚本、.deb/.rpm、Homebrew cask、多平台归档与 Docker 镜像
- 读取 .cursor/rules、.claude/rules 等既有项目规则文件并支持 AGENTS.md

## 适用场景

- 在终端、编辑器、浏览器和 Telegram 中继续同一个 Agent 会话
- 通过 cron 定时任务以 Markdown 文件配置周期性 Agent 运行
- 用 swarm 中继管理多台机器上的 Agent 节点
- 在容器集群中运行无运行时依赖的 Agent

## 场景标签

`AI 助手` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Coddy is a **harness**: the same agent core is reachable from the desktop app with `coddy desktop`, from a terminal
> L48: `coddy -t` checks the file and `coddy --dry-run` probes what it points at. Anthropic, NeuralDeep, ChatGPT sign-in t

## 星数曲线

```mermaid
xychart-beta
    title "coddy-project/coddy-agent 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 214 --> 239
    line [216, 217, 218, 221, 222, 223, 222, 223, 224, 225, 226, 227, 228, 229, 230, 231, 232, 234, 237, 237]
```

2026-12-03 216 → 2027-01-01 237（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e2842204e7da` · [字段定义](../../DATASET.md)*
