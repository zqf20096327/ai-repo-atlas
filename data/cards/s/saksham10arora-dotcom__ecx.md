# saksham10arora-dotcom/ecx

⭐ 156 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/saksham10arora-dotcom/ecx) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护 · 中文 README

**为多个编码代理提供共享记忆、危险命令防护与代理间邮件的桌面应用/插件**

ECX 让你使用的每个编码代理读写同一个笔记文件夹（vault）与 hot.md，从而在不同代理间延续任务上下文。核心机制包括：共享记忆同步（读取各代理本地会话记录并互相转交）、Claude Code 中对每条 shell 命令前置检查的危险防护、代理间邮件、qmd 本地索引的 vault 检索（keyword/向量/知识图谱三档）、MCP 记忆服务器，以及手机端 vault 同步。通过 Claude Code/Codex 插件市场或 install.sh 脚本安装，桌面应用（Mac/Windows/Linux）为可选下载。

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

- 多个编码代理共享同一 vault 与 hot.md，一处记忆处处可用
- Claude Code 危险防护在每条 Bash 命令运行前检查
- Agent mail 代理间留言及 Agent Room 多代理协作房间（桌面应用）
- 三档记忆检索：grep、qmd 关键词/向量、ChromaDB+LightRAG 知识图谱

## 适用场景

- 让 Claude Code 和 Codex 共享项目约定，无需重复说明
- 在手机上查看/使用代理记忆，笔记本合盖也能继续
- 给 Claude Code 加一道 shell 命令安全检查
- 多个代理各起草、互查，由人审批后应用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: **One memory for every coding agent you use, plus a danger guard for Claude Code.**
> L24: Works with Claude Code, Codex, Antigravity, OpenCode, Cursor / Grok Build, Copilot CLI, Cline and Amp.
> L26: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/ecx 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 152 --> 157
    line [153, 155, 156]
```

2026-12-21 153 → 2026-12-24 156（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5f6d60e9b2e3` · [字段定义](../../DATASET.md)*
