# coddy-project/coddy-agent

⭐ 228 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/coddy-project/coddy-agent) · [官网](https://coddy.dev) · 组织维护 · 中文 README

**单静态 Go 二进制的通用 Agent，多入口接入模型**

Coddy 是一个以静态 Go 二进制分发的通用 Agent harness：同一 agent 核心通过桌面应用、终端 TUI、ACP 编辑器接口、OpenAI 兼容 HTTP API 与内嵌 Web UI、Telegram/Pachca 网关、cron 调度器、swarm 中继和远程模式访问，共享 ~/.coddy 下的会话。机制上提供 ReAct 循环、文件系统与 shell 工具、MCP、rules/skills/subagents/hooks、后台任务、长期记忆与上下文压缩；可在 scratch/distroless 镜像中以只读根文件系统运行，无需额外运行时。模型侧需配置 OpenAI 兼容 provider 或 API key。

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

- 单静态二进制多入口：桌面、TUI、ACP 编辑器、HTTP API、Telegram、cron、swarm、远程模式
- ReAct 循环 + MCP、rules、skills、subagents、hooks、后台任务、长期记忆与上下文压缩
- 支持 scratch/distroless 只读根文件系统运行，无需运行时依赖
- 内置文档搜索与自配置（staged config_* 工具，需人工批准）

## 适用场景

- 在终端或编辑器里通过一个 Agent 完成代码任务的规划与执行
- 用 Telegram 或 cron 远程驱动同一套会话的 Agent
- 在容器集群中批量部署 Agent 节点并用 swarm 中继统一管理

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A general-purpose agent in one static Go binary.
> L19: Coddy is a **harness**: the same agent core is reachable from the desktop app with `coddy desktop`, from a terminal

## 星数曲线

```mermaid
xychart-beta
    title "coddy-project/coddy-agent 星数(近 18 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 208 --> 229
    line [209, 213, 214, 215, 216, 217, 218, 221, 222, 223, 222, 223, 224, 225, 226, 227, 228, 228]
```

2026-11-23 209 → 2026-12-22 228（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `041b4592ce05` · [字段定义](../../DATASET.md)*
