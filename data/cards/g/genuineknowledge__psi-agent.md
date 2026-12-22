# genuineknowledge/psi-agent

⭐ 4 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/genuineknowledge/psi-agent) · [官网](https://www.genuineknowledge.cn/haitun/) · 个人维护 · 中文 README

**进程隔离的 agent 框架，桌面 agent「海豚」的内核**

将 AI、Session 和 Channel 作为独立进程运行、通过 socket 通信的 Python agent 框架，进程间采用 OpenAI Chat Completions 协议（Unix socket/TCP/Windows 命名管道）。工具以 async 函数形式放入 tools/ 目录即生效，支持 REPL、CLI、Telegram、Gateway 网页控制台等多种入口、cron 定时任务、MCP 服务接入、逐工具权限控制与 JSONL 对话历史持久化。需 uv 与模型服务商 API key；PyPI 安装或源码运行，网页控制台从源码运行需先构建前端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI/Session/Channel 三进程隔离，经 socket 通信，可独立重启替换
- async 函数即工具，JSON schema 从签名与 docstring 生成，改动无需重启
- 支持 MCP 服务、工具权限（允许/询问/拒绝）与 cron 定时任务
- 可在 Python 内单进程直接构造 Agent，含流式输出与 hooks

## 适用场景

- 搭建自己的桌面或命令行 AI agent
- 把同一 agent 同时接到 REPL、Telegram bot 和网页控制台
- 为 agent 工具调用配置逐项审批的权限策略
- 用 cron 定时给 agent 发送周期性任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: psi-agent 是一个进程隔离的 agent 框架，AI、Session 和 Channel 各自作为独立进程运行，彼此通过 socket 连接。
> L16: - **进程隔离**。模型转发、agent 循环和界面是三个进程，彼此用 OpenAI Chat Completions 协议经 Unix socket、TCP 或 Windows 命名管道通信。重启、替换或调试其中一个，不影响另
> L86: 基础包里有内核、REPL 和 CLI 两个对话入口，以及 Gateway。要连 MCP 服务就装 `psi-agent[mcp]`，要用 Telegram 就装 `psi-agent[telegram]`，要跑桌面应用就装 `ps

## 星数曲线

```mermaid
xychart-beta
    title "genuineknowledge/psi-agent 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `11c82c03399d` · [字段定义](../../DATASET.md)*
