# saksham10arora-dotcom/everything-claude-codex

⭐ 153 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/saksham10arora-dotcom/everything-claude-codex) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护 · 中文 README

**为多个编码 Agent 提供共享记忆、危险命令防护与协同消息的基础设施**

面向同时使用多个编码 Agent 的开发者：让 Claude Code、Codex 等 9 种 Agent 读写同一 vault（笔记文件夹）与 hot.md，实现跨工具共享记忆与任务接力；内置 danger guard 在每条 Bash 命令执行前检查，可拦截 rm -rf 等危险命令；Agent 间可互发消息（agent mail）；可选 qmd 关键词/向量检索、记忆 MCP 服务器、手机 vault 同步与 10 个技能。通过 install.sh 或插件市场安装，需 git、Python 3.9+ 与 Claude Code 或 Codex。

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

- 多个 Agent 共享同一 vault 记忆，任务可跨工具接力（agent-sync）
- danger guard 在每条 shell 命令运行前检查并拦截危险命令
- 可选 qmd 检索（keyword/smart）与 Ollama 语义/知识图谱高级检索
- 10 个 skills、18 个 hooks、200+ 测试，跨 macOS/Linux/Windows

## 适用场景

- 在 Claude Code 开启任务后在 Codex 中继续而无需重复说明
- 拦截 Agent 误执行的 rm -rf 等危险 shell 命令
- 合上笔记本后用手机访问与同步 vault 笔记
- 让 Claude/Codex/Antigravity 互发消息协同完成任务

## 场景标签

`Agent 记忆` `知识库管理` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L1: ECX: everything claude codex. Claude Code and Codex working as one team, with one memory.
> L16: **One memory for every coding agent you use, and one guard for all of them.**
> L24: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/everything-claude-codex 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 96 --> 156
    line [102, 103, 101, 103, 110, 112, 119, 118, 119, 123, 124, 128, 129, 136, 135, 136, 135, 138, 140, 147, 151]
```

2026-11-20 102 → 2026-12-19 151（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `bb2f4fd18b6f` · [字段定义](../../DATASET.md)*
