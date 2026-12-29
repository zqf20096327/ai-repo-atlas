# mag123c/toktrack

⭐ 198 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mag123c/toktrack) · [官网](https://www.npmjs.com/package/toktrack) · 个人维护

**为 AI 编码 CLI 用户持久保存并统计 token 用量与成本**

Rust 编写的 CLI/TUI 工具，读取本地 AI 编码 CLI 的会话日志，聚合 token 与成本数据。针对 Claude Code 默认 30 天后删除会话数据的问题，提供持久缓存使历史在日志被删除后仍可查询；缓存查询约 0.04s。提供 5 标签页 TUI 仪表盘、daily/weekly/monthly/stats 命令（支持 JSON 输出）、按项目分解、可分享的文本/SVG 报告、shell 提示符集成、SSH 远程 Codex 日志同步，以及从本地历史生成 15 秒年度回顾视频。成本估算基于 LiteLLM 价格快照，可离线工作。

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

- 持久缓存：CLI 删除会话文件后历史仍保留
- 支持 11 种 AI 编码 CLI 的数据读取与统一仪表盘
- simd-json + rayon 并行解析（约 3 GiB/s），缓存查询约 0.04s
- 基于 LiteLLM 价格快照的成本估算，支持离线定价

## 适用场景

- 统一查看多个 AI 编码 CLI 的 token 与成本开销
- 保留超过 30 天的 Claude Code 用量历史
- 按项目维度追踪每日/每周/每月的模型花费
- 生成本地 AI 编码使用年度回顾视频

## 场景标签

 · 领域:开发者工具/LLM 用量监控

## 证据(README 行号)

> L11: **The token & cost tracker that never loses your history.** Most tools re-read your CLI's session files on every ru
> L13: Track usage across **all your AI coding CLIs** — Claude Code, GitHub Copilot CLI, Codex CLI, Gemini CLI, Qwen Code,
> L61: - **TUI Dashboard** — 5 tabs (Overview, Stats, Models, Projects, Audit) with daily/weekly/monthly views

## 星数曲线

```mermaid
xychart-beta
    title "mag123c/toktrack 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 194 --> 199
    line [195, 196, 197, 198, 198]
```

2026-11-30 195 → 2026-12-29 198（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ea20ce2fa66d` · [字段定义](../../DATASET.md)*
