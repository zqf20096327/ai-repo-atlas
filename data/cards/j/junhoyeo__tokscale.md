# junhoyeo/tokscale

⭐ 6,143 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/junhoyeo/tokscale) · [官网](https://tokscale.ai) · 个人维护

**给 AI 编码工具用户的终端用量追踪 CLI 与仪表盘**

Tokscale 是一个高性能 CLI 工具与可视化仪表盘（含 TUI 视图、3D 贡献图前端、Wrapped 2025 页面），通过读取各 AI 编码 agent 在本地的会话与用量数据文件（SQLite/JSONL/日志等）来统计 token 用量与成本，覆盖 OpenCode、Claude Code、Codex CLI、Gemini CLI、Cursor、Cline、Kiro、Devin、LM Studio、vLLM 等数十种客户端。用户可通过 `tokscale submit` 将用量数据提交到全球排行榜并生成公开主页。支持多语言 README。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取数十种 AI 编码 agent 的本地数据文件统计 token 用量与成本
- 提供 TUI 视图：总览、模型、每日汇总、会话详情、按小时统计
- 提交数据到全球排行榜并生成公开个人主页
- README 提供英/韩/日/中四种语言版本

## 适用场景

- 在终端汇总多个 AI 编码工具的 token 消耗与费用
- 查看按模型、按天、按小时的用量明细
- 将自己的用量数据提交到排行榜生成公开主页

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
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5928 --> 6162
    line [5947, 5952, 5953, 5956, 5967, 5983, 5991, 5982, 5987, 5994, 6006, 6018, 6035, 6040, 6046, 6055, 6063, 6072, 6082, 6089, 6093, 6098, 6105, 6127, 6139, 6143, 6143]
```

2026-12-04 5,947 → 2027-01-02 6,143（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `de599947ccdf` · [字段定义](../../DATASET.md)*
