# snomiao/agent-yes

⭐ 35 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/snomiao/agent-yes) · [官网](https://agent-yes.com) · 个人维护

**驱动多个 agent CLI 的元层工具：自动应答、监督与协调**

以 `ay <harness>` 命令驱动 Claude Code、Codex 等终端 agent 工具：底层 harness 提供模型访问与编码工作流，agent-yes 在其上增加进程监督、提示自动应答（auto-yes）、会话检查、消息投递、崩溃恢复与跨 harness 协调。支持终端、脚本、fleet 管理器与 web 控制台四种使用方式；各 agent 为独立进程，通过文件（pids.jsonl、FIFO、日志）协调而非中央守护进程。安装依赖 Bun/npm，且需自行安装并认证各被驱动的 harness。README 提示自动应答存在提示注入风险，仅应在可信仓库运行。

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

- 通过 ay <harness> 统一驱动 Claude、Codex、Copilot、Cursor、Grok、Auggie 等 CLI
- 自动应答常见确认提示，支持崩溃自动重启与空闲检测
- ay send 命名管道/管道输入向运行中的 agent 投递消息与流式数据
- ay serve 提供本地 web 控制台与可分享链接，fleet 管理具名角色

## 适用场景

- 批量运行多个编码 agent 并自动确认确认提示
- 把 CI 或其他工具的流式输出投递给运行中的 agent 处理
- 在脚本中监督 agent 进程并在崩溃后自动重启

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # agent-yes — a meta-harness for agent harnesses
> L7: Drive Claude Code, Codex, Copilot, Cursor, Qwen, and other agent harnesses through one command: **`ay <harness>`**.
> L9: The underlying harness provides model access, tools, and its coding workflow. agent-yes adds process supervision, pr

## 星数曲线

```mermaid
xychart-beta
    title "snomiao/agent-yes 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-11-26 32 → 2026-12-25 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `3bb8fe269640` · [字段定义](../../DATASET.md)*
