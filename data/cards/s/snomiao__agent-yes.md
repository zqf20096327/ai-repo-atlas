# snomiao/agent-yes

⭐ 34 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/snomiao/agent-yes) · [官网](https://agent-yes.com) · 个人维护

**驱动 Claude Code/Codex 等命令行 agent 的进程监督与编排工具**

agent-yes 是一个元编排层（meta-harness），通过 ay <harness> 统一启动、自动化、监督与协调 Claude Code、Codex、Copilot、Cursor、Grok、Auggie 等 agent CLI。底层 harness 负责模型访问与编码工作流，agent-yes 补充进程监督、提示自动应答、会话检查、消息投递、崩溃恢复与多 agent 协调，可从终端、脚本、fleet 管理器或 Web 控制台使用。安装需先自行安装各 harness 并完成其认证配置；工具会自动确认提示并执行命令，README 提示仅用于可信仓库以防提示注入。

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

- ay <harness> 统一驱动 Claude Code、Codex、Copilot、Cursor 等多种 agent CLI
- 自动应答常见确认提示（auto-yes）并支持崩溃自动重启
- 通过 pids.jsonl/FIFO/日志文件的进程协调，无中央守护进程
- ay send 支持从 stdin/流式管道向运行中 agent 投递消息

## 适用场景

- 在脚本或 CI 中长时间自动运行编码 agent 并自动确认提示
- 同时管理多个 agent 会话并互相转发任务消息
- 通过 Web 控制台或 fleet 文件集中管理一组 agent

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L1: # agent-yes — a meta-harness for agent harnesses
> L7: Drive Claude Code, Codex, Copilot, Cursor, Qwen, and other agent harnesses through one command: **`ay <harness>`**.
> L9: The underlying harness provides model access, tools, and its coding workflow. agent-yes adds process supervision, pr

## 星数曲线

```mermaid
xychart-beta
    title "snomiao/agent-yes 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-17", "2026-12-23"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-24 32 → 2026-12-23 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f98f99e0ba5c` · [字段定义](../../DATASET.md)*
