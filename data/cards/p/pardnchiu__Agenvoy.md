# pardnchiu/Agenvoy

⭐ 762 · Go · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**本地运行的 AI agent 工作流自动化工具（Go 单二进制）**

以单个 Go 二进制常驻本机运行的 AI agent：将对话拆解为步骤并调用工具交付结果，内存、调度、工具与凭据均存于本地（SQLite/OS keychain）。关键机制包括：无合适工具时自动调用无密钥公共 API 或生成并沙箱测试脚本工具；通过内置 MCP server 与 Claude Code、Codex 等 agent 共享工具库；一句话创建 cron 调度并推送结果。命令默认在 macOS sandbox-exec / Linux bwrap 沙箱内运行；Windows 经 WSL、Android 经内置 Terminal 或 Termux+Ubuntu 运行。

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

- 自动生成脚本工具并在沙箱测试，供多个 agent 经 MCP server 复用
- 一句话创建一次性/cron 调度任务，结果可推送 Telegram/Discord
- 三层记忆：上下文窗口、语义向量检索与 SQLite 全文归档
- 命令默认在 OS 原生沙箱内执行，网络默认关闭

## 适用场景

- 一句话把重复性工作变成定时任务并推送结果
- 让 Claude Code、Codex 与本工具共享同一套沙箱化工具库
- 接入 Ollama/LM Studio 实现提示词不出本机的私有运行
- 基于本地文件做检索问答（RAG）

## 场景标签

`AI 助手` `工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Run Agenvoy around the clock as a single Go binary. It stores memory, schedules, tools and credentials on your mach
> L121: - **Connects models and external services freely** — Route models by task and configure image generation, STT, TTS

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 671 --> 770
    line [679, 690, 693, 697, 695, 699, 684, 688, 693, 700, 710, 716, 724, 729, 738, 743, 754, 751, 746, 743, 744, 746, 748, 753, 759, 762]
```

2026-11-28 679 → 2026-12-27 762（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `17473e409ef3` · [字段定义](../../DATASET.md)*
