# coddy-project/coddy-agent

⭐ 228 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/coddy-project/coddy-agent) · [官网](https://coddy.dev) · 组织维护

**单静态 Go 二进制的通用 agent 运行载体，多入口共享会话**

以一个静态 Go 二进制提供通用 agent：同一 agent 核心可通过桌面应用、终端 TUI、编辑器 ACP 协议、内嵌 Web UI 的 OpenAI 兼容 API、Telegram/Pachca 网关与 cron 调度器接入，所有入口共享 ~/.coddy 下的会话。内置 ReAct 循环、文件与 shell 工具、MCP、规则、技能、子 agent、hooks、长期记忆与上下文压缩。无运行时依赖，可在 scratch/distroless 只读根文件系统容器中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面/TUI/ACP/HTTP API/Telegram/cron 多入口共享同一套会话
- 支持 MCP、技能（SKILL.md 转斜杠命令）、子 agent 与 hooks
- 会话目标模式：由第二个模型判定工具结果并确认目标达成
- Prometheus 指标导出与 swarm 中继管理多节点

## 适用场景

- 在终端或编辑器中运行编码 agent 完成代码任务
- 通过 Telegram 机器人随时随地继续与 agent 的对话
- 用 cron 定时任务驱动 agent 执行周期性工作
- 在容器集群中以只读根文件系统方式部署 agent

## 场景标签

`编码 Agent` `多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A general-purpose agent in one static Go binary.
> L10:  A desktop app, a console TUI, an ACP server for editors, an OpenAI-compatible API with an embedded web UI, a Teleg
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2d0e20ea961d` · [字段定义](../../DATASET.md)*
