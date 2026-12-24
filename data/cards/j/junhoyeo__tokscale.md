# junhoyeo/tokscale

⭐ 6,082 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/junhoyeo/tokscale) · [官网](https://tokscale.ai) · 个人维护

**终端 CLI：追踪多款 AI 编程 agent 的 token 用量与成本**

Tokscale 是一个 CLI 工具与可视化仪表盘，读取各 AI 编程 agent 在本地产生的会话/用量数据文件（SQLite、JSONL 等），汇总 token 消耗与成本，提供 TUI 视图（总览、按模型、按日、按小时、会话明细）及 Web 前端统计。支持读取的数据源覆盖数十个客户端（Claude Code、Codex CLI、Gemini CLI、Cursor、Cline、Devin 等），并支持将个人用量提交到全球排行榜生成公开主页。通过 npm/bunx 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取数十个 AI 编程 agent 的本地会话数据文件并汇总 token 用量
- TUI 提供总览、模型、每日、每小时与会话明细视图
- bunx tokscale submit 可提交用量到全球排行榜并生成公开主页
- 提供简体中文等多语言 README

## 适用场景

- 统计自己在多个 AI 编程工具上的 token 花费
- 按天/按模型分析 agent 使用情况
- 查看全球开发者的 token 用量排行榜

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: > A high-performance CLI tool and visualization dashboard for tracking token usage and costs across multiple AI codi
> L47: **Tokscale** helps you monitor and analyze your token consumption from:
> L43: > **Run `bunx tokscale@latest submit` to submit your usage data to the leaderboard and create your public profile!*

## 星数曲线

```mermaid
xychart-beta
    title "junhoyeo/tokscale 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5883 --> 6100
    line [5901, 5909, 5916, 5914, 5917, 5923, 5926, 5935, 5947, 5952, 5953, 5956, 5967, 5983, 5991, 5982, 5987, 5994, 6006, 6018, 6035, 6040, 6046, 6055, 6063, 6072, 6082]
```

2026-11-25 5,901 → 2026-12-24 6,082（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ea5e2543794b` · [字段定义](../../DATASET.md)*
