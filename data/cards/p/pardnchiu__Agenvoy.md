# pardnchiu/Agenvoy

⭐ 688 · Go · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**在本地机器上 24/7 运行的个人 AI agent 运行框架**

以单个 Go 二进制提供的本地 AI agent 框架：作为守护进程在用户自己的设备上运行，将对话拆解为步骤、调用工具并交付结果；缺少工具时自动查找无密钥公共 API 或生成并沙箱测试新工具，并通过内置 MCP 服务器把工具库共享给 Claude Code、Codex 等 agent。支持一句话创建 cron 定时任务、三层记忆、语音交互，会话/记忆/密钥保存在本机 SQLite 与系统钥匙串。通过 TUI、Web 面板、Telegram/Discord、REST API 交互；安装脚本支持 macOS/Linux，Windows 走 WSL，Android 可在内置 Terminal 或 Termux 的 Ubuntu 中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动生成工具：找不到合适工具时写入脚本工具并沙箱测试后复用
- 内置 MCP 服务器与客户端，工具库可跨 agent 共享
- 一句话创建一次性/cron 定时任务并推送结果
- 命令在 OS 原生沙箱（sandbox-exec/bwrap）中执行，密钥存于系统钥匙串

## 适用场景

- 让 agent 在自己电脑上完成多步骤任务并汇报结果
- 一句话创建每天定时执行并推送到 Telegram 的自动化任务
- 对本地文件做检索问答（RAG）
- 与 Claude Code、Codex 等 agent 共享同一套工具库

## 场景标签

`Agent 框架` `AI 助手` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Your private, local AI agent — running 24/7 on your own machine
> L87: Agenvoy is a Taiwan-developed AI Agent Harness by Pardn Chiu, built to turn conversation into completed work on you
> L210: |Auto tool generation|Calls a public API, or writes, sandbox-tests and registers a tool when none fits|

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 494 --> 717
    line [512, 570, 580, 586, 594, 599, 603, 604, 608, 615, 618, 621, 624, 628, 634, 642, 662, 671, 679, 690, 693, 697, 695, 699, 684, 688, 688]
```

2026-11-07 512 → 2026-12-07 688（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b9e7de1f219e` · [字段定义](../../DATASET.md)*
