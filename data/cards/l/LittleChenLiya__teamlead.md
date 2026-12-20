# LittleChenLiya/teamlead

⭐ 74 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/LittleChenLiya/teamlead) · [官网](https://www.npmjs.com/package/@xiangyixie/teamlead) · 个人维护 · 中文 README

**为 Claude Code/Codex 等 agent 提供任务编排的 CLI**

一个面向编码 agent 的编排工具：把一个目标拆分为可并行的子任务线，调用用户已安装并登录的 agent CLI（默认 claude，可选 codex/opencode）执行，逐线监控结果，最后合并为一份报告。运行状态落盘在 ~/.teamlead/state，进程被杀后可按记录恢复。同一引擎以 teamlead CLI、MCP 服务器和 DeepSeek Harness 插件三种形式提供。零运行时依赖，不存储任何 API key，复用子 agent CLI 自身的登录态；提供 --max-calls/--max-tokens/--deadline 三类开销与时长上限。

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
- 状态落盘支持进程中断后 resume 续跑
- 以 CLI、MCP server、DeepSeek Harness 插件三种形态分发
- --max-calls/--max-tokens/--deadline 三重开销上限，且 resume 只能收紧不能放宽

## 适用场景

- 把一个开发目标拆成多条子任务并行交给已登录的 agent CLI 执行
- 进程或主机重启后从磁盘记录恢复未完成的运行
- 通过 MCP 把编排能力接入 Codex/Claude Code 主机
- 通过 --agent-command 接入 Gemini CLI、Qwen Code、aider 等其他 agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A team lead for Codex, Claude Code and other coding agents: one goal becomes parallel task lines, verified artifacts
> L7: The same engine ships as the `teamlead` CLI, an MCP server and a DeepSeek Harness plugin. Your agent understands and
> L45: 2. It runs them with an agent CLI you already installed and logged in (default `claude`, or `--backend codex` / `--

## 星数曲线

```mermaid
xychart-beta
    title "LittleChenLiya/teamlead 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 67 --> 76
    line [68, 70, 72, 71, 72, 75, 74, 74]
```

2026-12-05 68 → 2026-12-20 74（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `711bcb7bf21f` · [字段定义](../../DATASET.md)*
