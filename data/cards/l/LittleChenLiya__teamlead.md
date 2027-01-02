# LittleChenLiya/teamlead

⭐ 74 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/LittleChenLiya/teamlead) · [官网](https://www.npmjs.com/package/@xiangyixie/teamlead) · 个人维护 · 中文 README

**为 Claude Code/Codex 等编程 agent 提供并行任务编排与可恢复运行记录**

一个面向编程 agent 的调度层 CLI：将一个目标拆分为可并行的子任务线，调用用户已登录的 agent CLI（默认 claude，可选 codex/opencode）执行，校验产物并合并为一份报告。状态落盘于 ~/.teamlead/state，进程被杀后可从记录的 plan 恢复；提供 --max-calls/--max-tokens/--deadline 三个开销上限，MCP server 形式可注册到 Codex/Claude Code 宿主，另提供 DeepSeek Harness 插件。要求 Node ≥ 22.15，零运行时依赖，不存储任何 key，复用子 agent 自身登录态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个目标拆分为并行子任务线，产物校验后合并为单一报告
- 状态落盘支持 resume：宿主重启或进程被杀后从同一 plan 继续
- 同一引擎提供 CLI、MCP server 与 DeepSeek Harness 插件三种形态
- --agent-command 自定义后端：Gemini CLI、Qwen Code、aider 等按 stdin/stdout 规则接入

## 适用场景

- 把一个开发目标拆给多个编程 agent 会话并行执行
- 长时间任务中断后从磁盘记录恢复继续运行
- 为 Codex/Claude Code 注册 MCP 服务与自动派发规则

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A team lead for Codex, Claude Code and other coding agents: one goal becomes parallel task lines, verified artifacts
> L7: The same engine ships as the `teamlead` CLI, an MCP server and a DeepSeek Harness plugin. Your agent understands and
> L44: 1. It reads the working directory and splits the goal into subtasks that can run at the same time.

## 星数曲线

```mermaid
xychart-beta
    title "LittleChenLiya/teamlead 星数(近 13 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 67 --> 76
    line [68, 70, 72, 71, 72, 75, 74, 73, 74, 73, 72, 74, 74]
```

2026-12-05 68 → 2027-01-02 74（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d5463317cb56` · [字段定义](../../DATASET.md)*
