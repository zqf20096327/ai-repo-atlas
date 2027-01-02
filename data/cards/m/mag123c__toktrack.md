# mag123c/toktrack

⭐ 200 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mag123c/toktrack) · [官网](https://www.npmjs.com/package/toktrack) · 个人维护

**为 AI 编码 CLI 用户持久追踪 token 用量与成本的 TUI 工具**

用 Rust 编写的命令行工具，读取多个 AI 编码 CLI（Claude Code、Copilot CLI、Codex CLI 等 11 种）的本地会话日志，聚合为统一的 token 与成本仪表盘。通过持久化缓存保留历史，即使上游 CLI 删除会话文件（30 天后）数据仍可查询；使用 simd-json 与 rayon 并行解析，缓存查询约 0.04 秒。提供 TUI 仪表盘、daily/weekly/monthly/stats 命令、JSON 输出、SVG 用量报告、年度回顾视频导出与 SSH 远端日志同步。成本按 LiteLLM 价格表估算并标记不确定项。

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

- 持久化缓存使成本历史在 CLI 删除会话文件后仍可保留
- 11 种 AI 编码 CLI 的用量聚合到统一 TUI 仪表盘（5 个标签页）
- 基于 LiteLLM 价格表的成本估算，含 cache/tier/fast 模式费率规则，离线使用打包价格快照
- npx 安装免 Rust 工具链，支持 macOS/Linux/Windows 二进制

## 适用场景

- 防止 Claude Code 30 天后删除会话导致成本历史丢失
- 在多个 AI 编码 CLI 间统一查看 token 与费用用量
- 按项目查看逐日、逐模型的 token 消耗明细
- 生成分享用量的年度回顾视频与 SVG 报告

## 场景标签

 · 领域:开发者工具/LLM 用量监控

## 证据(README 行号)

> L13: Track usage across **all your AI coding CLIs** — Claude Code, GitHub Copilot CLI, Codex CLI, Gemini CLI, Qwen Code,
> L59: - **Data Preservation** — Persistent cache keeps your cost history even after a CLI deletes its own session files
> L211: |CLI|Status|Data Location|

## 星数曲线

```mermaid
xychart-beta
    title "mag123c/toktrack 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 194 --> 201
    line [195, 196, 197, 198, 199, 200, 200]
```

2026-12-04 195 → 2027-01-02 200（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d5aa637a0b5a` · [字段定义](../../DATASET.md)*
