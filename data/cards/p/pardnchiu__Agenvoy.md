# pardnchiu/Agenvoy

⭐ 743 · Go · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**本地常驻的 AI agent 工具：一句话交任务并自动建工具**

以单个 Go 二进制运行的本地 agent harness：以 daemon 形式常驻用户自己的机器，把一句话请求拆解为步骤、调用或自动编写并沙箱测试工具，支持 cron/一次性定时任务、三层记忆、多模型按任务路由、本地文件检索（RAG）、Web 仪表盘实时语音（Gemini Live）。同时作为 MCP server，把工具库共享给 Claude Code、Codex 等 agent。数据与密钥保存在本地 SQLite 与 OS keychain，命令在 macOS sandbox-exec/Linux bubblewrap 沙箱中默认断网执行。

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

- 缺工具时自动查找无密钥公共 API 或编写、沙箱测试并注册新脚本工具
- 内置 MCP server/client，工具库可与 Claude Code、Codex 等 agent 共享
- 一句话创建定时任务并推送结果（Telegram/Discord），本地 daemon 无需开放入站端口
- 三层记忆：上下文窗口、语义向量检索与 SQLite 全文归档

## 适用场景

- 让 agent 查询实时天气、股价等数据并自动生成所需工具
- 每天定时执行汇报类任务并把结果推送到 Telegram
- 对本地文件做检索问答（如查找去年发票）
- 多个 AI agent 共用同一套沙箱工具库

## 场景标签

`AI 助手` `语音 Agent` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Your private, local AI agent — running 24/7 on your own machine
> L110: Agenvoy is a Taiwan-developed AI Agent Harness by Pardn Chiu, built to turn conversation into completed work on yo
> L116: - **Turns conversation into deliverable work** — Research live data, organize files, and complete multi-step tasks

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 603 --> 755
    line [615, 618, 621, 624, 628, 634, 642, 662, 671, 679, 690, 693, 697, 695, 699, 684, 688, 693, 700, 710, 716, 724, 729, 738, 743]
```

2026-11-18 615 → 2026-12-17 743（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `33a9e5aadb04` · [字段定义](../../DATASET.md)*
