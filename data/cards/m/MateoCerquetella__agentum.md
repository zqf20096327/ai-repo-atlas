# MateoCerquetella/agentum

⭐ 10 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/MateoCerquetella/agentum) · [官网](https://agentum.sh) · 个人维护

**自托管邮件/日历/笔记与编码代理的统一管理应用**

用 Rust 编写的自托管个人工作台，由两部分组成：Personal 空间提供多账户邮件（IMAP、Google/Microsoft 登录）、iCloud/Google/Outlook 日历、笔记与待办、日志与语音秘书（运行在本地 Ollama 模型上）；Agents 空间通过 agentd 守护进程在多台机器上运行并监管 Claude Code、Codex、OpenCode、Cursor 等编码代理线程，提供 diff、git、终端、看板与插件系统（内置 23 个插件）。架构为 hub（axum + SQLite）加 agentd，需要 Rust 工具链与 wasm 工具链编译，通过 systemd 服务与 TLS 代理部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账户邮件、日历、笔记、日志与语音秘书集成于单二进制 hub
- 通过 agentd 在任意机器运行 Claude Code/Codex/OpenCode/Cursor 线程并实时监管
- 秘书运行在本地 Ollama 模型，数据不经云服务商
- 插件系统（manifest + 服务端 + Web 端），内置 23 个插件

## 适用场景

- 在自有服务器上统一收发邮件、管理日历与笔记
- 在一个界面同时监管多台机器上的编码代理工作
- 用本地模型做私人助理并跨邮件/日历/笔记查询
- 以看板方式跟踪每个代理的任务进度与订阅用量

## 场景标签

`编码 Agent` `AI 助手` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L6: side: a private **Personal** space with an assistant that runs on your own model, and an **Agents**
> L30: - Threads for **Claude Code, Codex, OpenCode and Cursor** on any machine running `agentd`. Watch
> L68: - **`agentum`**, the hub: one binary with the web app embedded. It keeps your data in SQLite.

## 星数曲线

```mermaid
xychart-beta
    title "MateoCerquetella/agentum 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `e24c35e1a295` · [字段定义](../../DATASET.md)*
