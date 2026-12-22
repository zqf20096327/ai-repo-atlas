# devxdh/tokrim

⭐ 51 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://medium.com/@devdhanadiya07/your-ai-agent-is-wasting-90-of-its-tokens-on-gh-and-curl-51e53bbe0d96) · 个人维护

**压缩终端命令输出的本地 CLI，减少 coding agent 的 token 消耗**

用 Rust 编写的本地命令行工具，在 coding agent 读取命令输出前进行压缩：对 gh、kubectl、docker、git、pytest、cargo 等 29 种常用命令及任意管道输出应用固定规则，去除重复内容并保留错误、文件路径、行号、代码与退出码。被压缩的原文保存为本地备份文件并打印路径，供 agent 按需恢复，备份 24 小时后自动删除。通过 tkr init 向 Antigravity、Claude Code、Codex、Cursor 等 agent 的规则文件写入配置；100% 本地运行，无网络请求和额外 AI 调用。提供 REPORT.md 中的两套基准数据及复现脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 29 种常用 CLI 命令的输出压缩，保留错误、路径与代码
- 压缩原文保存为本地 .raw 备份文件并打印恢复路径，24 小时后自动删除
- tkr init 一条命令为 6 种 AI coding agent 及 AGENTS.md 写入配置
- 提供 76 条命令与 15 个 agent 任务的基准报告及复现脚本

## 适用场景

- 让 Claude Code、Codex 等编程 agent 在长会话中减少 token 开销
- 在 agent 读取 kubectl/docker/git 输出前去除重复日志
- 将 curl 抓取的长网页转为精简 Markdown 供 agent 阅读

## 场景标签

 · 领域:开发工具/LLM 基础设施

## 证据(README 行号)

> L5:  A small local tool that shortens long command results before your coding agent reads them.
> L22: **Tokrim** (`tkr`) runs on your computer before your agent reads that output. It removes the repetitive parts and k
> L31: - **Safe and private:** runs 100% locally with simple fixed rules — no extra AI calls, no accounts, no tracking, no

## 星数曲线

```mermaid
xychart-beta
    title "devxdh/tokrim 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 55
    line [7, 14, 18, 24, 37, 51]
```

2026-12-16 7 → 2026-12-22 51（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `61a7a24ccb4c` · [字段定义](../../DATASET.md)*
