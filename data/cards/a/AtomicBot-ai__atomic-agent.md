# AtomicBot-ai/atomic-agent

⭐ 3,662 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AtomicBot-ai/atomic-agent) · [官网](https://atomicagent.io) · 组织维护

**本地优先的 AI agent：在自己机器上驱动浏览器/文件/命令执行**

控制循环与全部状态运行在本机的终端 AI agent，可浏览网页、读写文件、执行经批准的 shell 命令、跨会话记忆上下文、定时跟进，并通过 MCP 调用外部工具。支持本地模型、云模型或 Fusion 模式（一个模型规划、多个 worker 执行）。默认捆绑自带的 TurboQuant llama.cpp，使小型量化模型在消费级硬件上支撑长会话。提供 CLI 与桌面应用（Tauri sidecar），支持从 Claude Code、Codex、Hermes 等多个 agent 迁移数据。README 标注为 developer preview，API 与行为仍在变动。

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

- 本地优先：控制循环与状态全部落盘在本机，本地模型免费使用
- 捆绑 TurboQuant llama.cpp，小型量化模型可支撑长会话
- Fusion 模式：一个模型规划、一组 worker 模型执行
- 支持从 Claude Code/Codex/Hermes/OpenClaw 等导入 skills、会话与记忆

## 适用场景

- 在本地机器上用小型量化模型运行多步骤 agent 任务
- 让 agent 自动化浏览器操作与文件整理
- 从其他 agent 工具迁移已有 skills 与会话数据

## 场景标签

`浏览器自动化` `推理引擎` `模型量化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### A local-first AI agent that runs on your machine, with local or cloud models.
> L7: Drives your browser, edits files, runs approved commands, and remembers context across sessions. Open source, runnin
> L26: A local-first AI agent that runs the control loop and all state on your machine. It works across your machine: brow

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/atomic-agent 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3582 --> 3669
    line [3589, 3590, 3594, 3597, 3599, 3602, 3605, 3613, 3619, 3622, 3625, 3621, 3623, 3633, 3637, 3638, 3640, 3641, 3643, 3645, 3648, 3652, 3655, 3661, 3662]
```

2026-11-25 3,589 → 2026-12-24 3,662（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `358f6631c2e1` · [字段定义](../../DATASET.md)*
