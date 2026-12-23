# coddy-project/coddy-agent

⭐ 228 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/coddy-project/coddy-agent) · [官网](https://coddy.dev) · 组织维护

**单静态 Go 二进制的通用 agent 运行时，多端接入同一会话**

以一个静态 Go 二进制提供通用 agent harness：ReAct 循环、文件系统与 shell 工具、MCP、规则、技能、子代理、hooks、后台任务、长期记忆与上下文压缩。同一 agent 核心可通过桌面应用、终端 TUI、ACP 编辑器接入、OpenAI 兼容 HTTP API 与内嵌 Web UI、Telegram/Pachca 网关、cron 调度器、swarm 中继和远程模式访问，全部共享 ~/.coddy 下的会话。运行于 scratch/distroless 镜像与只读根文件系统，无需额外运行时。MIT 许可。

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

- 单静态二进制，多种接入面（桌面/TUI/ACP/Web API/Telegram/调度器/swarm）共享同一会话
- 支持 MCP、技能（SKILL.md 斜杠命令）、子代理与 hooks 机制
- 会话目标模式下由第二模型与只读验证器判定目标完成
- 上下文压缩、长期记忆子代理与跨平台会话导出

## 适用场景

- 在终端、编辑器和浏览器中继续同一场 agent 对话
- 以 cron 定时任务驱动 agent 自动运行会话
- 通过 swarm 中继管理多台节点上的 Coddy 实例
- 让 agent 操作浏览器标签页并审批每次站点访问

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A general-purpose agent in one static Go binary.
> L19: Coddy is a **harness**: the same agent core is reachable from the desktop app with `coddy desktop`, from a terminal
> L48: `coddy -t` checks the file and `coddy --dry-run` probes what it points at. Anthropic, NeuralDeep, ChatGPT sign-in t

## 星数曲线

```mermaid
xychart-beta
    title "coddy-project/coddy-agent 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 208 --> 229
    line [209, 213, 214, 215, 216, 217, 218, 221, 222, 223, 222, 223, 224, 225, 226, 227, 228, 228]
```

2026-11-24 209 → 2026-12-23 228（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cd9a9837a89f` · [字段定义](../../DATASET.md)*
