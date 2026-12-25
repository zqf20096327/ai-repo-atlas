# junhoyeo/tokscale

⭐ 6,089 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/junhoyeo/tokscale) · [官网](https://tokscale.ai) · 个人维护

**在终端追踪多种 AI 编码 agent 的 token 用量与成本**

Tokscale 是一个 CLI 工具加可视化面板，用于追踪多个 AI 编码 agent 的 token 消耗与成本。工作方式是读取各 agent 在本地的会话数据文件（如 Claude Code 的 ~/.claude/projects/、Codex CLI 的 ~/.codex/sessions/ 等约 60 个客户端的数据位置），汇总为总量、按模型、按日、按会话、按小时的统计视图，并通过 TUI 展示 Overview/Models/Daily/Session 等页面。用户可运行 submit 命令将用量数据提交到全球排行榜并生成公开主页。支持环境变量覆盖各客户端数据目录。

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

- 读取约 60 个 AI 编码 agent 的本地会话数据统计 token 用量与成本
- TUI 面板提供总量、按模型、按日、按会话、按小时等视图
- 支持 submit 命令提交数据到全球 token 排行榜并生成公开主页
- 各客户端数据路径支持环境变量覆盖

## 适用场景

- 统计我在 Claude Code、Codex CLI 等 agent 上的 token 花费
- 按模型和按日查看编码 agent 的用量分布
- 把个人用量提交到排行榜生成公开主页

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: > A high-performance CLI tool and visualization dashboard for tracking token usage and costs across multiple AI codi
> L47: **Tokscale** helps you monitor and analyze your token consumption from:

## 星数曲线

```mermaid
xychart-beta
    title "junhoyeo/tokscale 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5891 --> 6107
    line [5909, 5916, 5914, 5917, 5923, 5926, 5935, 5947, 5952, 5953, 5956, 5967, 5983, 5991, 5982, 5987, 5994, 6006, 6018, 6035, 6040, 6046, 6055, 6063, 6072, 6082, 6089]
```

2026-11-26 5,909 → 2026-12-25 6,089（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `445853e522d5` · [字段定义](../../DATASET.md)*
