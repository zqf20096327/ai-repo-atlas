# junhoyeo/tokscale

⭐ 6,006 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/junhoyeo/tokscale) · [官网](https://tokscale.ai) · 个人维护

**终端 CLI：统计多个 AI 编码 agent 的 token 用量与成本**

Tokscale 是一个 CLI 工具加可视化面板（含 TUI 视图），读取各 AI 编码 agent 在本地写入的会话数据文件（SQLite、JSONL 等），汇总 token 用量、成本、按模型/按日/按会话的统计，并支持通过 submit 命令将用量提交到公开排行榜生成个人主页。覆盖 OpenCode、Claude Code、Codex CLI、Cursor、Gemini CLI 等 60+ 客户端，支持多语言 README，通过 npm 分发。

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

- 读取 60+ AI 编码 agent 的本地会话数据，统一汇总 token 用量与成本
- 提供 TUI 视图：总览、按模型、按日、按会话、按小时统计
- 3D 贡献图前端与 Wrapped 2025 年度报告
- submit 命令将用量提交到公开排行榜并生成公开主页

## 适用场景

- 查看我各编码 agent 的每日 token 消耗与费用
- 对比不同 agent/模型的用量占比
- 把我的用量提交到排行榜生成公开统计主页

## 场景标签

 · 领域:开发工具/用量分析

## 证据(README 行号)

> L3: > A high-performance CLI tool and visualization dashboard for tracking token usage and costs across multiple AI codi
> L47: **Tokscale** helps you monitor and analyze your token consumption from:
> L49: |Logo|Client|Data Location|

## 星数曲线

```mermaid
xychart-beta
    title "junhoyeo/tokscale 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 5848 --> 6020
    line [5862, 5867, 5873, 5878, 5881, 5885, 5889, 5901, 5909, 5916, 5914, 5917, 5923, 5926, 5935, 5947, 5952, 5953, 5956, 5967, 5983, 5991, 5982, 5987, 5994, 6006]
```

2026-11-17 5,862 → 2026-12-16 6,006（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `cbad939a45fc` · [字段定义](../../DATASET.md)*
