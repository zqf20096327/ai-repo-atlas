# dPeluChe/trs

⭐ 18 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/dPeluChe/trs) · [官网](https://usetrs.dev) · 个人维护

**压缩终端命令输出以降低 AI coding agent token 消耗的 CLI**

trs 是一个 Rust 编写的命令行工具：在任何命令前加 `trs` 前缀（或通过 `trs init` 接入 AI agent），它解析命令输出并生成精简版本，供人与 LLM 共同阅读。对 git、cargo、npm、pytest 等提供专用解析器，无解析器的命令仅做空白与 ANSI 清理。通过 hook 接入 18 个 AI coding agent，附带四个互补工具：rewrite（输入压缩）、output-saver（输出规则块）、audit-docs、ingest（预算感知的仓库摘要）。破坏性命令与交互式程序不做改写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 git/cargo/npm/pytest 等提供专用输出解析器，六种输出格式（compact/JSON/CSV/TSV/agent/raw）
- 通过 programmatic hook/plugin/rules 三种方式接入 18 个 AI coding agent
- trs ingest 生成预算感知、增量更新的仓库 Markdown 摘要
- 安全机制：不改写破坏性命令、交互式程序与 shell 内建命令

## 适用场景

- 降低 AI coding agent 会话中命令输出的 token 开销
- 让 Claude Code / Codex CLI 等工具读到的终端输出更紧凑
- 生成可粘贴进 agent 上下文的仓库结构摘要

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L24: Prefix any command with `trs` (or let `trs init` wire it into your AI tool for you). The binary spawns your command
> L71: Eighteen agents supported end-to-end. Programmatic hook for Claude Code, Gemini CLI, Grok Build app (formerly Curso
> L199: - `trs rewrite`: input compression on every AI-agent tool call.

## 星数曲线

```mermaid
xychart-beta
    title "dPeluChe/trs 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-10", "2026-12-22"]
    y-axis "stars" 14 --> 19
    line [15, 16, 18, 18]
```

2026-11-23 15 → 2026-12-22 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3e033a1b530f` · [字段定义](../../DATASET.md)*
