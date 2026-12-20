# Suren878/matrixclaw

⭐ 24 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Suren878/matrixclaw) · [官网](https://matrixclaw.foresko.com) · 个人维护

**终端与 Telegram 的常驻本地 AI 助手与编码 agent 运行时**

以 Go 守护进程 matrixclawd 为核心：会话上下文、文件、工具历史、审批、内存、定时任务持久化在本地 SQLite；终端 TUI、Telegram bot、内置 Web 客户端共享同一会话，客户端退出不中断任务。工具调用前可设 allow/ask/deny 审批规则，提供检查点回滚（/undo、/rewind）、计划模式、目标循环、子代理与外部代理接入，并按会话/模型/天统计费用与限额。安装脚本下载 Release 二进制，源码构建需 Go 1.26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 守护进程持有会话状态，TUI/Telegram/Web/HTTP API 多客户端共享
- 工具审批规则与 shell 沙箱（bubblewrap/Landlock/sandbox-exec）
- 每次改动前的影子 git 检查点与 /undo、/rewind 回滚
- MCP 双向支持：可用 MCP 服务器作工具，也可向外暴露自身工具

## 适用场景

- 在终端发起编码任务，手机上通过 Telegram 审批工具调用
- 长期驻留的会话需持久化记忆与历史搜索
- 按天/按模型设预算上限控制 agent 运行成本
- 定时触发的自动化 AI 任务推送至客户端

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L8: **MatrixClaw is an always-on, local-first AI assistant and coding-agent runtime
> L98: ## An alternative to OpenClaw, Claude Code, Codex and OpenCode

## 星数曲线

```mermaid
xychart-beta
    title "Suren878/matrixclaw 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-04", "2026-12-20"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-21 22 → 2026-12-20 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `83643c81d842` · [字段定义](../../DATASET.md)*
