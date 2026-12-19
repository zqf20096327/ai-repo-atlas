# LittleChenLiya/teamlead

⭐ 74 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/LittleChenLiya/teamlead) · [官网](https://www.npmjs.com/package/@xiangyixie/teamlead) · 个人维护 · 中文 README

**为 coding agent 提供并行任务编排与可恢复运行记录的工具**

teamlead 是一个面向 Claude Code、Codex、OpenCode 等 coding agent 的编排层：将一个目标拆分为可并行的子任务线，调用用户已登录的 agent CLI 执行，逐线监控失败原因，最后合并为一份报告。状态保存在本地磁盘（~/.teamlead/state），进程被杀后可从记录的计划恢复。同一引擎以 CLI、MCP server 和 DeepSeek Harness 插件三种形式分发，Node ≥22.15、零运行时依赖，不存储任何密钥，子进程复用宿主 CLI 的登录态。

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

- 一个目标拆分为并行子任务线并合并为单一报告
- 状态落盘支持进程中断后 resume 恢复
- 以 CLI、MCP server 与 DSH 插件三种形式分发
- --max-calls/--max-tokens/--deadline 三个独立的开销与时间上限

## 适用场景

- 将一个开发目标分派给多个 agent 会话并行处理
- 宿主重启或进程被杀后从原计划继续任务
- 对 agent 运行的调用次数、token 用量和时长设置硬上限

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
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19"]
    y-axis "stars" 67 --> 76
    line [68, 70, 72, 71, 72, 75, 74]
```

2026-12-05 68 → 2026-12-19 74（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c9893edd5774` · [字段定义](../../DATASET.md)*
