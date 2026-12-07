# AtomicBot-ai/atomic-agent

⭐ 3,621 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/AtomicBot-ai/atomic-agent) · [官网](https://atomicagent.io) · 组织维护

**本地优先的 CLI AI 代理：在个人电脑上驱动浏览器、文件与命令执行**

以 TypeScript 编写的终端 AI 代理，控制循环与状态全部留在本机：可浏览网页、读写文件、执行经批准的 shell 命令、跨会话记忆上下文、调用 MCP 外部工具、安排后续任务。默认走内置 TurboQuant 版 llama.cpp，使小型量化 GGUF 模型在消费级硬件上支撑长会话；也支持云模型或 Fusion 模式（规划模型+工作者池）。提供 TUI 界面、HTTP/Tauri sidecar 嵌入方式、从 Claude Code/Codex/Hermes 等迁移数据的导入工具，以及 Linux 桌面应用。README 注明当前为 developer preview。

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

- 本地优先：控制循环、状态与记忆均在用户磁盘上，本地模型免费使用
- 内置 TurboQuant llama.cpp，小型量化模型可在消费级硬件上长会话运行
- Fusion 模式：一个模型规划、多个工作者模型执行
- 支持从 Claude Code、Codex、Hermes、OpenClaw 等导入技能/会话/记忆

## 适用场景

- 在本地模型上运行能操作浏览器和文件的 AI 代理
- 让代理跨会话记住上下文并安排后续任务
- 通过 HTTP 或 Tauri sidecar 把代理嵌入自己的应用

## 场景标签

`浏览器自动化` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### A local-first AI agent that runs on your machine, with local or cloud models.
> L26: A local-first AI agent that runs the control loop and all state on your machine. It works across your machine: brow
> L126: > Developer preview. APIs, commands, config, and behavior are still moving, so pin a release if you need a stable 

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/atomic-agent 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3324 --> 3745
    line [3422, 3359, 3472, 3599, 3634, 3655, 3672, 3682, 3692, 3699, 3710, 3596, 3587, 3588, 3589, 3590, 3594, 3597, 3599, 3602, 3605, 3613, 3619, 3622, 3625, 3621]
```

2026-11-07 3,422 → 2026-12-07 3,621（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `0f2306cd431d` · [字段定义](../../DATASET.md)*
