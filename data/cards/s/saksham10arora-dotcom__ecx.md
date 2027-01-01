# saksham10arora-dotcom/ecx

⭐ 217 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/saksham10arora-dotcom/ecx) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护 · 中文 README

**为多个编码 agent 提供共享记忆、危险命令防护与手机访问的工具**

ECX 为 Claude Code、Codex、Cursor、Antigravity、OpenCode 等编码 agent 提供一个共享记忆库（vault）：所有 agent 读写同一组 Markdown 笔记与 hot.md，并可互相查看最新消息，任务可在不同 agent 间交接。在 Claude Code 中对每条 shell 命令执行 danger guard 检查。可选组件包括 agent mail、qmd 记忆库检索、语义搜索+知识图谱（ChromaDB/LightRAG）、MCP server 与手机 vault 同步。提供 Mac/Windows/Linux 桌面应用与终端安装两种方式，需已有至少一个已登录的 agent。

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

- 多个编码 agent 共享同一 vault 记忆，跨工具任务交接
- Claude Code 中对每条 Bash 命令运行 danger guard
- 可选 qmd 检索与 ChromDB+LightRAG 语义/图谱搜索（本地运行）
- 通过私有 GitHub repo 同步 vault 实现手机访问

## 适用场景

- 在 Claude Code 开始任务、在 Codex 中继续而不重复说明背景
- 让多个 agent 围绕同一目标各自起草并互相校验
- 合上笔记本后在手机上继续查阅 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L24: Works with Claude Code, Codex, Antigravity, OpenCode, Cursor / Grok Build, Copilot CLI, Cline and Amp.
> L26: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr
> L79: Everything in the left column is free, local and in this repo. The app is optional.

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/ecx 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 147 --> 224
    line [153, 155, 156, 172, 189, 197, 218, 217]
```

2026-12-21 153 → 2027-01-01 217（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `b68d14d74bff` · [字段定义](../../DATASET.md)*
