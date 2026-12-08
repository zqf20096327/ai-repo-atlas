# AtomicBot-ai/atomic-agent

⭐ 3,623 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/AtomicBot-ai/atomic-agent) · [官网](https://atomicagent.io) · 组织维护

**本地优先的终端 AI agent：在本机跑开源模型完成任务**

在用户机器上运行控制循环与全部状态的命令行 AI agent：可浏览网页、读写文件、执行经批准的 shell 命令、跨会话记忆上下文、定时跟进，并通过 MCP 调用外部工具。支持本地模型、云端模型或两者混合的 Fusion 模式（一个模型规划、一组 worker 执行）。内置 TurboQuant 优化的 llama.cpp 运行时，使小型量化模型在消费级硬件上完成长任务；提供 TUI、CLI、HTTP 嵌入与 Tauri sidecar，带桌面应用与 Linux 各发行版软件包。README 注明处于 developer preview 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 TurboQuant llama.cpp，本地量化模型长任务低内存运行
- Fusion 模式：一个模型规划、多个 worker 执行
- 支持从 Claude Code/Codex/Hermes/OpenClaw 等 agent 迁移数据
- GAIA L1 基准 69.8%（53 任务），与 Hermes 对比数据公开

## 适用场景

- 在本机用本地模型自动化浏览器操作与文件处理
- 通过 MCP 让 agent 调用外部工具完成多步任务
- 需要数据不出本机的 agent 工作流

## 场景标签

`浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### A local-first AI agent that runs on your machine, with local or cloud models.
> L7: Drives your browser, edits files, runs approved commands, and remembers context across sessions. Open source, runnin
> L26: A local-first AI agent that runs the control loop and all state on your machine. It works across your machine: brow

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/atomic-agent 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3324 --> 3745
    line [3359, 3472, 3599, 3634, 3655, 3672, 3682, 3692, 3699, 3710, 3596, 3587, 3588, 3589, 3590, 3594, 3597, 3599, 3602, 3605, 3613, 3619, 3622, 3625, 3621, 3621]
```

2026-11-08 3,359 → 2026-12-08 3,621（+262）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `09917714c846` · [字段定义](../../DATASET.md)*
