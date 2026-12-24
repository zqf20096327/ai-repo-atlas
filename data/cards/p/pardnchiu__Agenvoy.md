# pardnchiu/Agenvoy

⭐ 748 · Go · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**本地运行的 Go 单二进制 AI agent，用于自动化工作流**

以单个 Go 二进制常驻本地运行，将对话拆解为步骤并调用工具完成任务：无现成工具时自动寻找无密钥公共 API 或编写脚本工具并在沙箱中测试后复用。数据（记忆、日程、工具、凭据）存于本机 SQLite 与系统钥匙串；命令默认在 macOS sandbox-exec/Linux bubblewrap 沙箱中运行。内置 MCP server，可将工具共享给 Claude Code、Codex 等 agent；支持 cron 调度、三层记忆、多模型按任务分发，并通过 Telegram/Discord 向外连接。Windows 经 WSL、Android 经 Termux+Ubuntu 运行。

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

- 自动生成工具：检测能力缺口→调用公共 API 或编写并沙箱测试脚本工具
- 内置 MCP server，与 Claude Code/Codex 共享同一工具库
- 一句话创建 cron 调度任务并推送结果
- 三层记忆：上下文窗口、语义向量检索与 SQLite 全文归档

## 适用场景

- 让 agent 自动完成多步骤任务并汇报结果
- 一句话把重复工作变成定时自动化并推送到 Telegram
- 对本地文件做检索问答（RAG）
- 为多个 AI agent 提供统一的沙箱工具库

## 场景标签

`AI 助手` `工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Agenvoy — a local AI agent for workflow automation
> L110: Agenvoy is a Taiwan-developed AI Agent Harness by Pardn Chiu, built to turn conversation into completed work on yo
> L116: - **Turns conversation into deliverable work** — Research live data, organize files, and complete multi-step tasks

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 631 --> 765
    line [642, 662, 671, 679, 690, 693, 697, 695, 699, 684, 688, 693, 700, 710, 716, 724, 729, 738, 743, 754, 751, 746, 743, 744, 746, 748]
```

2026-11-25 642 → 2026-12-24 748（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b943c4b4ee7d` · [字段定义](../../DATASET.md)*
