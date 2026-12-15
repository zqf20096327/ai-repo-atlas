# coddy-project/coddy-agent

⭐ 224 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/coddy-project/coddy-agent) · [官网](https://coddy.dev) · 组织维护

**单静态 Go 二进制的通用 agent 运行时，多界面接入 LLM**

以一个静态 Go 二进制提供通用 agent：核心 agent 可从桌面应用、终端 TUI、编辑器（ACP 协议）、浏览器/OpenAI 兼容 HTTP API、Telegram、cron 调度器等多个入口访问，所有界面共享 `~/.coddy` 下的会话。支持 ReAct 循环、文件与 shell 工具、MCP、rules、skills、subagents、hooks、后台任务、长期记忆与上下文压缩。可在 scratch/distroless 镜像中以只读根文件系统运行，无需额外运行时。安装覆盖脚本、.deb/.rpm、Homebrew、Docker 镜像与源码构建。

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

- 同一 agent 核心通过桌面/TUI/ACP/HTTP API/Telegram/cron 多界面访问并共享会话
- 支持 MCP、rules、skills、subagents、hooks、后台任务、长期记忆与上下文压缩
- 提供 OpenAI 兼容 API 与内嵌 Web UI、Prometheus 指标导出、swarm 中继与远程模式
- 单静态二进制，可在 distroless 镜像只读根文件系统下运行

## 适用场景

- 在终端和编辑器里运行编码 agent 并延续同一会话
- 通过 cron 定时任务让 agent 自动执行作业
- 用 Telegram 或浏览器远程访问家中/服务器上的 agent
- 管理多节点 agent 集群（swarm relay）

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A general-purpose agent in one static Go binary.
> L19: Coddy is a **harness**: the same agent core is reachable from the desktop app with `coddy desktop`, from a terminal
> L48: `coddy -t` checks the file and `coddy --dry-run` probes what it points at. Anthropic, NeuralDeep, ChatGPT sign-in t

## 星数曲线

```mermaid
xychart-beta
    title "coddy-project/coddy-agent 星数(近 15 点)"
    x-axis ["2026-11-16", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 207 --> 225
    line [208, 209, 213, 214, 215, 216, 217, 218, 221, 222, 223, 222, 223, 224, 224]
```

2026-11-16 208 → 2026-12-15 224（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8241e7a90046` · [字段定义](../../DATASET.md)*
