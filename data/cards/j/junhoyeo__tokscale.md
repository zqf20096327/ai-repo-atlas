# junhoyeo/tokscale

⭐ 5,956 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/junhoyeo/tokscale) · [官网](https://tokscale.ai) · 个人维护

**终端里统计多个 AI 编码代理 token 用量与成本的 CLI 工具**

以 CLI/TUI 形式运行的工具：从 60 余个 AI 编码客户端的本地数据文件（SQLite、JSONL、JSON 会话记录等）读取 token 用量，借助 LiteLLM 定价数据计算成本，提供总览、模型、按日、按小时、会话详情等 TUI 视图与 3D 贡献图前端；支持将用量数据提交到公开排行榜并生成个人档案。面向使用多个 AI 编码代理、想在终端汇总用量与开销的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 60+ 个 AI 编码客户端的本地会话数据（Claude Code、Codex、Cursor、Gemini CLI、Cline 等）
- 基于 LiteLLM 定价数据实时计算成本，支持阶梯定价与缓存 token 折扣
- TUI 提供总览/模型/日汇总/小时/会话详情等视图
- bunx tokscale submit 提交用量到全球排行榜并生成公开档案

## 适用场景

- 汇总我在多个 AI 编码代理上的 token 消耗
- 查看每日/每小时的用量与成本趋势
- 把我的用量提交到排行榜生成公开档案

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L3: > A high-performance CLI tool and visualization dashboard for tracking token usage and costs across multiple AI codi
> L47: **Tokscale** helps you monitor and analyze your token consumption from:
> L118: Get real-time pricing calculations using 🚅 LiteLLM's pricing data, with support for tiered pricing models and cach

## 星数曲线

```mermaid
xychart-beta
    title "junhoyeo/tokscale 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5797 --> 5970
    line [5811, 5824, 5834, 5844, 5849, 5852, 5855, 5862, 5867, 5873, 5878, 5881, 5885, 5889, 5901, 5909, 5916, 5914, 5917, 5923, 5926, 5935, 5947, 5952, 5953, 5956, 5956]
```

2026-11-08 5,811 → 2026-12-08 5,956（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `b2f0804d7779` · [字段定义](../../DATASET.md)*
