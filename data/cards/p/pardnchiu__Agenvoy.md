# pardnchiu/Agenvoy

⭐ 746 · Go · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**本地运行的 Go 单二进制 AI agent，自动化工作流**

以单个 Go 二进制运行的本地 AI agent harness：将请求拆解为步骤、调用工具并交付结果，数据（会话、记忆、调度）存于本机 SQLite，密钥存于系统 keychain，命令默认在 macOS sandbox-exec / Linux bubblewrap 沙箱中运行。当无现成工具时，agent 调用无密钥公共 API 或自动编写并沙箱测试脚本工具；内建 MCP server，使 Claude Code、Codex 等 agent 共享同一工具库；支持一句话创建 cron 调度任务并推送结果到 Telegram/Discord。安装命令针对 macOS/Linux，Windows 走 WSL，Android 走内置 Terminal 或 Termux+Ubuntu。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具自动生成：检测能力缺口→调用公共 API 或编写、沙箱测试并注册新工具
- 内建 MCP server 与 client，工具库可与 Claude Code/Codex 等 agent 共享
- 三层记忆：上下文窗口、语义向量检索与 SQLite 全文归档
- 本地数据与沙箱执行：SQLite 本地存储、OS 原生沙箱、密钥入系统 keychain

## 适用场景

- 一句话创建定时任务并把结果推送到 Telegram/Discord
- 本地文件问答与检索（RAG）
- 让 Claude Code/Codex 复用同一套自定义工具库
- 连接 GitHub/Notion/Linear/Stripe 等 12 个连接器完成多步工作

## 场景标签

`AI 助手` `工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L110: Agenvoy is a Taiwan-developed AI Agent Harness by Pardn Chiu, built to turn conversation into completed work on yo
> L229: OpenClaw, Hermes Agent, DeepSeek Harness and pi are TypeScript or Python projects; Agenvoy's core is a single Go b
> L234: |MCP server & client|Shares every sandboxed tool with Claude Code, Codex and any MCP client; calls external MCP se

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 622 --> 766
    line [634, 642, 662, 671, 679, 690, 693, 697, 695, 699, 684, 688, 693, 700, 710, 716, 724, 729, 738, 743, 754, 751, 746, 743, 744, 746]
```

2026-11-24 634 → 2026-12-23 746（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ab5b870d6d48` · [字段定义](../../DATASET.md)*
