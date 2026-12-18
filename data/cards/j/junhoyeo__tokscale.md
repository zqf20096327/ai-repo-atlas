# junhoyeo/tokscale

⭐ 6,040 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/junhoyeo/tokscale) · [官网](https://tokscale.ai) · 个人维护

**终端里追踪多个 AI 编码 agent 的 token 用量与成本**

Tokscale 是一个 CLI 工具与可视化仪表盘，从本地各 AI 编码 agent 的数据文件中读取会话记录，统计 token 用量与成本，提供 TUI 概览、模型维度统计、按日汇总、会话详情等视图。它列出了 50+ 个被追踪客户端（Claude Code、Codex CLI、Gemini CLI、Cursor 等）及其数据文件位置，并支持通过 `tokscale submit` 将用量提交到公开排行榜生成个人主页。提供 npm 分发，README 提供英/韩/日/中多语言版本。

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

- 从本地数据文件读取 50+ 个 AI 编码 agent 的会话用量
- TUI 提供概览、模型、按日汇总、会话详情、按小时统计等视图
- 全局排行榜与公开个人主页（`tokscale submit`）
- README 提供英/韩/日/中四种语言

## 适用场景

- 查看自己在 Claude Code、Codex 等工具上的 token 消耗和费用
- 在公开排行榜上分享自己的 agent 用量数据
- 按模型维度分析不同编码 agent 的成本构成

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L3: > A high-performance CLI tool and visualization dashboard for tracking token usage and costs across multiple AI codi
> L47: **Tokscale** helps you monitor and analyze your token consumption from:
> L49: |Logo|Client|Data Location|

## 星数曲线

```mermaid
xychart-beta
    title "junhoyeo/tokscale 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5857 --> 6051
    line [5873, 5878, 5881, 5885, 5889, 5901, 5909, 5916, 5914, 5917, 5923, 5926, 5935, 5947, 5952, 5953, 5956, 5967, 5983, 5991, 5982, 5987, 5994, 6006, 6018, 6035]
```

2026-11-19 5,873 → 2026-12-18 6,035（+162）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1e022b0c38c4` · [字段定义](../../DATASET.md)*
