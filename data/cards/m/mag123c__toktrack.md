# mag123c/toktrack

⭐ 198 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mag123c/toktrack) · [官网](https://www.npmjs.com/package/toktrack) · 个人维护

**为 AI 编码 CLI 用户提供统一的 token 用量与成本追踪面板**

用 Rust 编写的命令行工具，读取本地各 AI 编码 CLI 的会话日志（Claude Code、Copilot CLI、Codex CLI、Gemini CLI 等十种），解析 token 用量并按 LiteLLM 价格快照或来源自带价格计算美元成本。核心机制是持久化缓存：即使上游 CLI 删除超过 30 天的会话数据，历史仍保留，缓存查询约 0.04 秒。提供 TUI 面板（5 个标签页）、daily/weekly/monthly/stats 命令、SVG 报告、shell 提示符集成、SSH 远程 Codex 日志同步，以及生成本地年度回顾视频。成本为估算值，以美元显示，无货币设置。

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

- 持久化缓存：上游 CLI 删除 30 天会话数据后历史仍可查询
- 一个面板汇总 10 种 AI 编码 CLI 的用量与成本
- simd-json + rayon 并行解析，缓存查询约 0.04 秒
- 支持 SSH 远程 Codex 日志同步与本地年度回顾视频生成

## 适用场景

- 查看我在多个 AI 编码 CLI 上的总 token 花费
- 保留被 Claude Code 清理的历史成本记录
- 按项目统计各仓库的 AI 使用开销
- 在 shell 提示符里显示当天 AI 支出

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: **The token & cost tracker that never loses your history.** Most tools re-read your CLI's session files on every ru
> L60: - **Multi-CLI Support** — Claude Code, GitHub Copilot CLI, Codex CLI, Gemini CLI, Qwen Code, OpenCode, PI Agent, An
> L63: - **CLI Commands** — `daily`, `weekly`, `monthly`, `stats` with JSON output support

## 星数曲线

```mermaid
xychart-beta
    title "mag123c/toktrack 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-14", "2026-12-24", "2026-12-27"]
    y-axis "stars" 194 --> 198
    line [196, 195, 196, 197, 197]
```

2026-11-28 196 → 2026-12-27 197（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cc187b12be13` · [字段定义](../../DATASET.md)*
