# saksham10arora-dotcom/everything-claude-codex

⭐ 155 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/saksham10arora-dotcom/everything-claude-codex) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护 · 中文 README

**为多个编码 agent 提供共享记忆与危险命令防护的工具**

ECX 通过共享的笔记库（vault）与 hot.md，让 Claude Code、Codex 及 9 种编码 agent 读写同一份记忆，任务可在不同 agent 间交接而无需重复说明。机制包括：每次 Bash 命令执行前的 danger guard 检查、agent 间邮件通信、基于 qmd 的三级记忆检索（grep 关键词/向量/知识图谱）、MCP server 暴露记忆、手机端 git 同步访问。提供 10 个 skills、18 个 hooks，支持 macOS/Linux/WSL/Windows，安装脚本可重复运行且会备份被修改的设置文件。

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

- 多个编码 agent 共享同一 vault 记忆与 hot.md
- danger guard 在每条 shell 命令执行前检查
- 三级记忆检索：grep、qmd 关键词/向量、ChromaDB+LightRAG 知识图谱
- --with-phone 通过私有 git 仓库实现手机端访问

## 适用场景

- 在 Claude Code 开始任务、在 Codex 中继续而不重复上下文
- 拦截 agent 生成的高危 shell 命令
- 合上笔记本后在手机上继续查看和搜索 agent 记忆
- 为 vault 配置语义检索与知识图谱查询

## 场景标签

`Agent 记忆` `编码 Agent` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L16: **One memory for every coding agent you use, and one guard for all of them.**
> L24: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr
> L161: |Agents, one memory|**9**|Claude Code and Codex natively; Antigravity, OpenCode, Cursor, Gemini CLI, Copilot CLI, 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b25672be1605` · [字段定义](../../DATASET.md)*
