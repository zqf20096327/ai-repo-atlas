# LittleChenLiya/teamlead

⭐ 75 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/LittleChenLiya/teamlead) · [官网](https://www.npmjs.com/package/@xiangyixie/teamlead) · 个人维护 · 中文 README

**为编码 agent 提供目标拆分、并行任务线与可恢复运行记录的编排 CLI**

以 CLI、MCP 服务器和 DeepSeek Harness 插件三种形态分发的编排引擎：读取工作目录后将一个目标拆分为可并行的子任务，调用用户已安装并登录的 agent CLI（默认 claude，可选 codex/opencode，或经 --agent-command 接入任意满足 stdin/stdout 约定的命令）执行，监控每条任务线并在失败时保留原因，最终合并为一份报告。状态落盘于 ~/.teamlead/state，进程被杀死后可从记录的计划继续。要求 Node ≥ 22.15，零运行时依赖，不存储任何密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个目标拆分为并行子任务线并合并为单一报告
- 状态落盘，进程中断后可 resume 从同一计划继续
- 内置 claude/codex/opencode 后端，--agent-command 接入任意 agent 命令
- 同一引擎以 CLI、MCP 服务器（6 个工具）和 Claude Code 插件形式提供

## 适用场景

- 把一个目标分派给多个编码 agent 会话并行执行
- 宿主重启或进程被杀后从磁盘状态恢复运行
- 通过 MCP 让 Codex/Claude Code 宿主按自动派发规则调用编排能力

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A team lead for Codex, Claude Code and other coding agents: one goal becomes parallel task lines, verified artifacts
> L7: The same engine ships as the `teamlead` CLI, an MCP server and a DeepSeek Harness plugin. Your agent understands and
> L44: 1. It reads the working directory and splits the goal into subtasks that can run at the same time.

## 星数曲线

```mermaid
xychart-beta
    title "LittleChenLiya/teamlead 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 67 --> 76
    line [68, 70, 72, 71, 72, 75, 75]
```

2026-12-05 68 → 2026-12-18 75（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0e738bb2087d` · [字段定义](../../DATASET.md)*
