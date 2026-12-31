# pardnchiu/Agenvoy

⭐ 787 · Go · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**Go 单二进制本地 AI agent，自动化工作流并经 MCP 共享工具**

以单个 Go 二进制运行于本机的 AI agent harness：将对话拆解为步骤、调用工具并交付结果，数据存于本地 SQLite，密钥存于系统钥匙串，命令默认沙箱执行。核心机制包括：无现成工具时自动查找/编写脚本工具并沙箱测试后复用、内置 MCP server 将工具库共享给 Claude Code 与 Codex 等客户端、单句创建 cron 定时任务并推送结果（Telegram/Discord）、三层记忆（上下文/向量检索/SQLite 归档）。WebUI 与 TUI 声明由 AI 辅助构建。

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

- 自动工具生成：调用无密钥公共 API 或沙箱内编写并测试脚本工具
- 内置 MCP server，向 Claude Code、Codex 等共享同一工具库
- 定时任务（one-shot/cron）由单句创建并推送结果
- 单 Go 二进制，本地 daemon 经 Telegram/Discord 对外连接不开入站端口

## 适用场景

- 用一句话把定时汇报任务（如每日股价推送）变成自动化
- 让多个 AI agent 共享同一套沙箱工具库
- 对本机文件做检索问答（RAG）
- 通过 Telegram/Discord 远程私有访问本机 agent

## 场景标签

`AI 助手` `工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Agenvoy — a local AI agent for workflow automation
> L109: Agenvoy is a Taiwan-developed AI Agent Harness by Pardn Chiu, built to turn conversation into completed work on yo
> L226: ## Everything in one Go binary

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 674 --> 797
    line [697, 695, 699, 684, 688, 693, 700, 710, 716, 724, 729, 738, 743, 754, 751, 746, 743, 744, 746, 748, 753, 759, 762, 769, 782, 787]
```

2026-12-02 697 → 2026-12-31 787（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `29ac98d6a56b` · [字段定义](../../DATASET.md)*
