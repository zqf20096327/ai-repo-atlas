# LittleChenLiya/teamlead

⭐ 75 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/LittleChenLiya/teamlead) · [官网](https://www.npmjs.com/package/@xiangyixie/teamlead) · 个人维护 · 中文 README

**为 coding agent 编排并行任务线的 CLI/MCP 调度器**

面向使用 Claude Code、Codex、OpenCode 等 agent CLI 的开发者：将一个目标拆分为可并行的子任务线，调用已安装并登录的 agent CLI 执行，逐线监控成败并合并为一份报告。同一引擎以 teamlead CLI、MCP server 与 DeepSeek Harness 插件三种形态发布；状态保存在磁盘（~/.teamlead/state），进程被杀后可按记录恢复运行；不存储任何密钥，复用各 CLI 自身的登录态。支持 --agent-command 接入任意符合 stdin/stdout 规则的命令。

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

- 一个目标拆为并行子任务线，产出经工作目录核验的产物与合并报告
- 状态落盘，进程中断后可从原计划恢复（resume/status/report/cancel）
- 以 CLI、MCP server、DeepSeek Harness 插件三形态分发，MCP 暴露 6 个工具
- --agent-command 可接入 Gemini CLI、Qwen Code、aider 等任意 stdin/stdout 命令

## 适用场景

- 把跨文件改动拆成多条并行任务线由已登录的 agent CLI 执行
- 宿主重启或进程被杀后从同一计划恢复未完成的运行
- 通过 MCP 在 Codex/Claude Code 宿主内以自然语言触发编排运行

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A team lead for Codex, Claude Code and other coding agents: one goal becomes parallel task lines, verified artifacts
> L7: The same engine ships as the `teamlead` CLI, an MCP server and a DeepSeek Harness plugin. Your agent understands and
> L45: 2. It runs them with an agent CLI you already installed and logged in (default `claude`, or `--backend codex` / `--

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4ab94e10f880` · [字段定义](../../DATASET.md)*
