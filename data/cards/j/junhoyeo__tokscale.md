# junhoyeo/tokscale

⭐ 6,149 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/junhoyeo/tokscale) · [官网](https://tokscale.ai) · 个人维护

**在终端追踪多个 AI 编码代理 token 用量与成本的 CLI 工具**

Tokscale 是一个高性能 CLI 工具与可视化仪表盘，用于追踪多个 AI 编码代理的 token 用量与成本。它通过读取各代理客户端在本地磁盘写入的会话数据（SQLite、JSONL、日志等）来汇总统计，覆盖 Claude Code、Codex CLI、Gemini CLI、Cursor、Copilot、Cline、Kimi、Qwen、Devin 等数十种客户端。提供 TUI 视图（概览、模型、日汇总、会话详情、小时分布）与 3D 贡献图前端，并可运行 submit 命令将用量数据提交至全球排行榜生成公开档案。工具本身不产生模型输出，仅做本地用量数据的读取、统计与展示。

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

- 读取数十种 AI 编码代理的本地会话数据并统一统计 token 用量
- 提供 TUI 仪表盘：概览、模型分布、日汇总、会话详情、小时视图
- 可通过 bunx tokscale submit 将用量提交至全球排行榜并生成公开档案
- 提供 npm 发布与多语言 README

## 适用场景

- 在终端查看自己在各 AI 编码代理上的 token 消耗与费用
- 按日/小时/会话维度分析个人 AI 编码用量
- 将用量数据提交至公开排行榜生成个人主页

## 场景标签

 · 领域:开发者工具/AI 编码用量分析

## 证据(README 行号)

> L3: > A high-performance CLI tool and visualization dashboard for tracking token usage and costs across multiple AI codi
> L43: > **Run `bunx tokscale@latest submit` to submit your usage data to the leaderboard and create your public profile!*
> L47: **Tokscale** helps you monitor and analyze your token consumption from:

## 星数曲线

```mermaid
xychart-beta
    title "junhoyeo/tokscale 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5928 --> 6162
    line [5947, 5952, 5953, 5956, 5967, 5983, 5991, 5982, 5987, 5994, 6006, 6018, 6035, 6040, 6046, 6055, 6063, 6072, 6082, 6089, 6093, 6098, 6105, 6127, 6139, 6143, 6143]
```

2026-12-04 5,947 → 2027-01-02 6,143（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `bc7dccdb9e13` · [字段定义](../../DATASET.md)*
