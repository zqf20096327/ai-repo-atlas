# naet001/vale

⭐ 6 · V · 推送 2026-12-10 · [GitHub](https://github.com/naet001/vale) · 个人维护

**V 语言编写、连接任意 OpenAI 兼容 API 的终端 AI 编码助手**

用 V 语言实现的编码 agent，通过终端 UI 与任意 OpenAI 兼容 chat completions API 交互，提供 read/write/edit/bash 四个工具，支持 plan/build 两种模式（build 模式免审批执行命令）、流式输出、steering、中断与诊断日志。可编译为常驻 daemon（SQLite 存储记忆、定时任务、审批与工具执行），配套 vale-tui 客户端经 bearer token 连接 daemon；写文件与 shell 调用需逐次审批。需 V 0.5+ 与 C 编译器，源码内置依赖无需另装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- read/write/edit/bash 四工具，plan 模式只读、build 模式免审批
- SQLite 支持的 daemon：记忆、cron 定时任务、24 小时过期审批
- TUI 支持流式输出、thinking 块、steering、@ 文件引用与 ! shell 输入
- daemon API 要求 bearer token，写/bash 工具调用需 y/n 审批

## 适用场景

- 在终端里让 agent 读写文件和执行 shell 命令完成编码任务
- 对接自建 OpenAI 兼容服务器作为模型后端
- 以 daemon 形式 24/7 常驻并管理定时任务与记忆

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A coding agent in V. It talks to any OpenAI-compatible chat
> L108: `vale-tui` (built by `make tui`) is a thin client for `vale-daemon`: it
> L167: The daemon gates `write` and `bash` tool calls behind per-call approval

## 星数曲线

```mermaid
xychart-beta
    title "naet001/vale 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-27", "2026-12-29"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-14 5 → 2026-12-29 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d7382d8da1ea` · [字段定义](../../DATASET.md)*
