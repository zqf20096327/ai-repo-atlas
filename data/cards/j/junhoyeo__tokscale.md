# junhoyeo/tokscale

⭐ 6,127 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/junhoyeo/tokscale) · [官网](https://tokscale.ai) · 个人维护

**终端里追踪多个 AI 编码 agent 的 token 用量与成本**

Tokscale 是一个 CLI 工具与可视化仪表盘，通过读取各 AI 编码 agent 在本地磁盘留下的会话记录、SQLite 数据库与日志文件，统计并展示 token 用量、成本、会话与按小时的统计，支持 TUI 的概览、模型、每日汇总、会话详情等视图，并可通过 submit 命令将用量提交到全球排行榜生成公开主页。覆盖 OpenCode、Claude Code、Codex CLI、Gemini CLI、Cursor 等数十种客户端，数据来源为本地文件解析或官方 API 同步。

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

- 读取数十种 AI 编码 agent 的本地会话数据并统计 token 用量与成本
- 提供 TUI 视图：概览、模型、每日汇总、会话详情、按小时统计
- 支持 3D 贡献图前端与 Wrapped 2025 年度报告
- 可通过 submit 命令提交用量数据至全球排行榜

## 适用场景

- 在终端汇总查看我用的多个 AI 编码工具各消耗多少 token
- 分析某段时间内各模型的使用成本
- 把用量提交到公开排行榜生成个人主页

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3: > A high-performance CLI tool and visualization dashboard for tracking token usage and costs across multiple AI codi
> L47: **Tokscale** helps you monitor and analyze your token consumption from:

## 星数曲线

```mermaid
xychart-beta
    title "junhoyeo/tokscale 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 5903 --> 6147
    line [5923, 5926, 5935, 5947, 5952, 5953, 5956, 5967, 5983, 5991, 5982, 5987, 5994, 6006, 6018, 6035, 6040, 6046, 6055, 6063, 6072, 6082, 6089, 6093, 6098, 6105, 6127]
```

2026-12-01 5,923 → 2026-12-30 6,127（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a19f7f981f84` · [字段定义](../../DATASET.md)*
