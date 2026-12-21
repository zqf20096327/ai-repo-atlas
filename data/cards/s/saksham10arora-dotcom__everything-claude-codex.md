# saksham10arora-dotcom/everything-claude-codex

⭐ 155 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/saksham10arora-dotcom/everything-claude-codex) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护 · 中文 README

**为多个编码 Agent 提供共享记忆与危险命令防护的插件**

ECX 是一组 Claude Code / Codex 插件与安装脚本：让 Claude Code、Codex、Cursor、Gemini CLI 等编码 Agent 读取同一个笔记库（vault）与 hot.md 共享记忆，支持跨 Agent 传递上下文与 Agent 间邮件；每个 shell 命令执行前经 danger guard 检查。含 10 个 skills、18 个 hooks，可选 qmd 关键词/向量检索、MCP 记忆服务器、手机同步（私有 GitHub 仓库）。需 git 与 Python 3.9+，本地运行，MIT 许可，桌面应用尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个编码 Agent 共享同一 vault 与 hot.md 记忆
- danger guard 在每条 Bash 命令执行前检查
- 三级记忆检索：grep / qmd 关键词 / ChromaDB+LightRAG 语义检索
- 手机访问 vault：回复后同步到私有 GitHub 仓库

## 适用场景

- 在一个 Agent 开任务、换另一个 Agent 继续，无需重复解释
- 拦截 Agent 生成的高危 shell 命令（如 rm -rf）
- 合上笔记本后用手机查看和检索笔记库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: ECX: everything claude codex. Claude Code and Codex working as one team, with one memory.
> L18: Works with Claude Code, Codex, Antigravity, OpenCode, Cursor / Grok Build, Gemini CLI, Copilot CLI, Cline and Amp.
> L24: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/everything-claude-codex 星数(近 21 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 96 --> 160
    line [101, 103, 110, 112, 119, 118, 119, 123, 124, 128, 129, 136, 135, 136, 135, 138, 140, 147, 151, 153, 155]
```

2026-11-22 101 → 2026-12-21 155（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `64f35f28e3ba` · [字段定义](../../DATASET.md)*
