# snomiao/agent-yes

⭐ 34 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/snomiao/agent-yes) · [官网](https://agent-yes.com) · 个人维护

**驱动 Claude Code、Codex 等 agent CLI 的元调度工具**

agent-yes（命令 ay）是一个元层调度工具：启动、自动化、监督并协调 Claude Code、Codex、Copilot、Cursor、Qwen 等已有的 agent CLI。底层 harness 提供模型访问与工作流，agent-yes 在其上添加进程监督、自动应答确认提示、会话检查、消息投递、崩溃恢复与多 harness 协调。各实例为独立进程，通过文件（pids.jsonl、FIFO、日志）协作，无需中心守护进程；提供 fleet 管理器与 Web 控制台。安全提示指出自动应答可能被提示注入利用，仅应在可信仓库运行。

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

- 通过 ay <harness> 单一命令驱动多种 agent CLI
- 自动应答常见确认提示并支持崩溃自动重启
- ay send 支持从 stdin/JSONL 流向 agent 投递消息
- 独立进程架构：无中心守护进程，经文件协调

## 适用场景

- 让 agent CLI 长时间运行任务而无需逐条确认提示
- 用脚本或 Web 控制台同时管理多个 agent 会话
- 把 GitHub 事件、日志流等外部输出转投给运行中的 agent

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # agent-yes — a meta-harness for agent harnesses
> L7: Drive Claude Code, Codex, Copilot, Cursor, Qwen, and other agent harnesses through one command: **`ay <harness>`**.
> L9: The underlying harness provides model access, tools, and its coding workflow. agent-yes adds process supervision, pr

## 星数曲线

```mermaid
xychart-beta
    title "snomiao/agent-yes 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-17", "2026-12-19"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-20 32 → 2026-12-19 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `83f385ea9c1e` · [字段定义](../../DATASET.md)*
