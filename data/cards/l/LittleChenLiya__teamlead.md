# LittleChenLiya/teamlead

⭐ 68 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/LittleChenLiya/teamlead) · [官网](https://www.npmjs.com/package/@xiangyixie/teamlead) · 个人维护 · 中文 README

**给 coding agent 配团队领班：一句目标拆并行任务线，汇总成报告**

同一引擎提供 CLI、MCP 工具与 DeepSeek Harness 插件三种形态：读取工作目录后把目标拆成可并行子任务，调用本机已登录的 agent 命令（默认 claude，可选 codex/opencode）执行，进度与产物校验后合并为一份报告。状态落盘于 ~/.teamlead/state，进程被杀后可从原计划 resume 接着跑。要求 Node ≥ 24.9，零运行时依赖，不存 key，子任务只支持一层委派，一次调用能答完的简单任务不适用。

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

- 一句目标拆成并行任务线（默认最多四条并发），合并输出报告
- 状态落盘支持断点续跑，宿主重启或进程被杀后 resume
- 内置 claude/codex/opencode 三种后端，其他命令经 --agent-command 接入
- 提供 setup 一键注册 MCP 并写入宿主自动调度规则，修改前备份

## 适用场景

- 把一个目标拆成多条线在多个会话间并行推进
- 长任务跑一半中断后从原计划继续执行
- 在 Codex/Claude Code 中通过自然语言自动派活

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 Codex、Claude Code 等 coding agent 配一个团队领班：一句目标，拆成并行任务线，跑完验收产物、断点续跑，最后合并成一份报告。
> L7: 同一个引擎提供 `teamlead` 命令行、MCP 工具和 DeepSeek Harness 插件。你的 agent 负责理解和调用，teamlead 负责调度、执行和留下可恢复的运行记录。
> L43: 2. 用你机器上已经装好、已经登录的 agent 命令跑子任务（默认 `claude`，也可以 `--backend codex` 或 `--backend opencode`）。

## 星数曲线

```mermaid
xychart-beta
    title "LittleChenLiya/teamlead 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-09"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-05 68 → 2026-12-09 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d71457c63497` · [字段定义](../../DATASET.md)*
