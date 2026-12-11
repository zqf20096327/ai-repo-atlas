# AtomicBot-ai/atomic-agent

⭐ 3,633 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/AtomicBot-ai/atomic-agent) · [官网](https://atomicagent.io) · 组织维护

**本地优先 AI agent：在你机器上运行开源权重模型驱动浏览器与文件操作**

在本地运行控制循环与全部状态的 AI agent，支持浏览网页、读取编辑文件、执行经批准的 shell 命令、检查文档、跨会话记忆上下文、调度后续任务，并通过 MCP 调用外部工具。可用本地模型、云模型或同时在 Fusion 模式下运行（一个模型规划、一组 worker 执行），可经 HTTP 或 Tauri sidecar 嵌入应用。自带 TurboQuant 定制的 llama.cpp，提供 CLI（TUI 界面）与桌面应用，支持从 Claude Code、Codex、Hermes 等其他 agent 导入数据。README 标注为开发者预览版，API 与行为仍在变动。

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

- 控制循环与状态全部留在本机，本地模型免费使用
- Fusion 模式：一个模型规划、一组 worker 执行
- 内含 TurboQuant 定制 llama.cpp，小型量化模型可在消费级硬件上长时间多步运行
- 支持 MCP 外部工具调用，并提供从 Claude Code/Codex/Hermes 等的迁移导入

## 适用场景

- 在本地用小模型让 agent 自动浏览网页与处理文件
- 通过 TUI 管理会话、记忆与定时任务
- 把 agent 经 HTTP 或 Tauri sidecar 嵌入自己的应用

## 场景标签

`浏览器自动化` `推理引擎` `模型量化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### A local-first AI agent that runs on your machine, with local or cloud models.
> L26: A local-first AI agent that runs the control loop and all state on your machine. It works across your machine: brow

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/atomic-agent 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3575 --> 3722
    line [3634, 3655, 3672, 3682, 3692, 3699, 3710, 3596, 3587, 3588, 3589, 3590, 3594, 3597, 3599, 3602, 3605, 3613, 3619, 3622, 3625, 3621, 3623, 3633, 3633]
```

2026-11-12 3,634 → 2026-12-11 3,633（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `596182a848fd` · [字段定义](../../DATASET.md)*
