# brokspace/brok

⭐ 15 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/brokspace/brok) · [官网](https://brokspace.org) · 组织维护

**本地优先的开发工作区搜索与编码 agent 工具集**

面向开发者的本地工作区工具：基于 tree-sitter 对 Rust/Python/JS/TS/Go/Java/C# 做整符号索引，支持语义+关键词混合搜索，可离线且不依赖 LLM。通过 MCP 向 Claude Code、Cursor、Copilot、Codex 等编码 agent 提供 brok_search 与记忆工具及技能；支持 `brok setup llm` 一键配置 Ollama 或 LM Studio 本地模型，也可选托管模型。含跨会话记忆、多仓库 Meta Workspace、事件驱动 shards、SKILL.md 技能共享。提供 macOS/Linux/Windows 安装脚本、Homebrew、APT 与 Cargo 安装；Windows 需 VC++ Redistributable，Intel Mac 仅文本搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- tree-sitter 符号级索引（7 种语言）+ 语义/关键词混合搜索，离线可用、无需 LLM
- MCP 服务器与 `brok setup agents` 将 brok_search、记忆工具与技能接入主流编码 agent
- `brok setup llm` 按机器规格配置本地模型，支持 Ollama 或 LM Studio
- 事件驱动 shards 与 SKILL.md 技能的自定义扩展机制

## 适用场景

- 在终端或编辑器内对单个仓库或 monorepo 做跨模块代码搜索
- 让 Claude Code/Cursor 等编码 agent 通过 MCP 检索本地代码与记忆
- 断网或无配额时用本地 LLM 回答代码问题
- 编写 SKILL.md 与 shard 固化团队工作流

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L49: - **Your coding agent, Brokspace-aware.** `brok setup agents` gives Claude
> L51:  (MCP) and a set of proven engineering **skills**.
> L62: - **A local LLM in one step.** `brok setup llm` sizes a model to your machine

## 星数曲线

```mermaid
xychart-beta
    title "brokspace/brok 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-30"]
    y-axis "stars" 11 --> 18
    line [12, 13, 14, 15, 16, 17, 16, 15, 15]
```

2026-12-01 12 → 2026-12-30 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cc58554dc489` · [字段定义](../../DATASET.md)*
