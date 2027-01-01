# coddy-project/coddy-agent

⭐ 237 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/coddy-project/coddy-agent) · [官网](https://coddy.dev) · 组织维护

**单静态 Go 二进制的通用 agent：多端接入同一会话**

Coddy agent 以一个静态 Go 二进制承载同一 agent 核心，可从桌面应用、终端 TUI、编辑器（ACP 协议）、浏览器/HTTP、Telegram、cron 调度等多种入口访问，所有入口共享 ~/.coddy 下的会话。提供 ReAct 循环、文件系统与 shell 工具、MCP、规则、技能、子 agent、钩子、后台任务、长期记忆与上下文压缩。可运行于 scratch/distroless 只读根文件系统容器，无需额外运行时；发布渠道含安装脚本、.deb/.rpm、Homebrew cask、多平台归档与容器镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个静态 Go 二进制覆盖桌面/终端/编辑器/浏览器/Telegram/cron 六类入口，共享会话
- 支持 SKILL.md 技能、子 agent 委派、钩子（hooks.json 形状）与 MCP 服务器
- 上下文压缩、长期记忆子 agent、/goal 目标模式与看门狗
- Prometheus 指标导出、swarm 中继与远程模式

## 适用场景

- 在终端和编辑器中运行编码 agent 并跨入口续接同一会话
- 通过 Telegram 机器人或 cron 定时任务驱动 agent 会话
- 在容器集群中部署多节点 agent 并用 swarm 中继管理

## 场景标签

`编码 Agent` `多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A general-purpose agent in one static Go binary.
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `00de5534fea4` · [字段定义](../../DATASET.md)*
