# mag123c/toktrack

⭐ 197 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/mag123c/toktrack) · [官网](https://www.npmjs.com/package/toktrack) · 个人维护

**AI 编程 CLI 的本地 token 用量与成本追踪仪表盘**

用 Rust 编写的 CLI/TUI 工具：读取 Claude Code、Copilot CLI、Codex、Gemini CLI 等多个 AI 编程 CLI 的本地会话日志，建立持久化缓存以避免 CLI 30 天删除会话数据导致历史丢失；提供 5 个标签页的 TUI 仪表盘、daily/weekly/monthly/stats 命令、按项目拆分、SVG 报告和年度回顾视频导出。成本由 LiteLLM 价格表估算或直接读取日志自带价格，支持离线价目快照与自定义 pricing.toml。视频导出需 Node.js 18+，安装无需 Rust 工具链。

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

- 持久缓存防止 CLI 30 天删除会话后历史丢失
- 10 个 AI 编程 CLI 的用量汇总到一个仪表盘
- simd-json + rayon 解析，缓存查询约 0.04 秒
- 支持 SSH 远程 Codex 日志同步与自定义价格表

## 适用场景

- 追踪我在多个 AI 编程 CLI 上的 token 花费
- 保留超过 30 天的历史用量与成本记录
- 按项目查看每天、每个模型的用量明细

## 场景标签

 · 领域:开发者工具/LLM 用量与成本监控

## 证据(README 行号)

> L13: Track usage across **all your AI coding CLIs** — Claude Code, GitHub Copilot CLI, Codex CLI, Gemini CLI, Qwen Code,
> L59: - **Data Preservation** — Persistent cache keeps your cost history even after a CLI deletes its own session files
> L203: |CLI|Status|Data Location|

## 星数曲线

```mermaid
xychart-beta
    title "mag123c/toktrack 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-14", "2026-12-24", "2026-12-25"]
    y-axis "stars" 194 --> 198
    line [196, 195, 196, 197, 197]
```

2026-11-26 196 → 2026-12-25 197（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f7f46537ccab` · [字段定义](../../DATASET.md)*
