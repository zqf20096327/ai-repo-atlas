# maziluiosif/oxi

⭐ 37 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/maziluiosif/oxi) · [官网](https://maziluiosif.github.io/oxi/) · 个人维护

**让开发者在同一对话中切换多个编程 Agent 并保留上下文的桌面应用**

oxi 是一个 Rust 编写的桌面工作区，将 Claude Code、Codex、Cursor、GitHub Copilot 等编程 Agent 与 API、本地模型汇入同一对话：中途切换 Agent 时上下文随之保留，Orchestrator 模式可在隔离 git worktree 中并行调度多个 worker Agent 并合并结果。内置浏览器面板、55+ MCP 连接器、可编辑 diff 编辑器、PDF/表格/文档查看器、离线 Whisper 语音输入与本地图片生成。面向拥有一个或多个 Agent 订阅/API key 的开发者。约 70 MB 内存占用，macOS/Linux/Windows/Android 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一对话切换 Claude Code/Codex/Cursor/Copilot 等 Agent，上下文随切换保留
- Orchestrator 多 Agent 团队在隔离 git worktree 并行工作并合并回未提交变更
- 55+ MCP 连接器一键接入，内置共享浏览器面板与可编辑 diff 编辑器
- 本地模型：安装 llama-server 并运行 HuggingFace GGUF，支持 LM Studio/Ollama/llama.cpp 三模式连接

## 适用场景

- 在同一个聊天里让 Claude Code 修完 bug 后切给 Codex 复查
- 把大任务拆给多个并行 Agent 在不同 worktree 同时改代码
- 订阅配额耗尽时自动切换到其他已配置的模型或本地模型
- 在 App 内直接查看 PDF/Excel/文档并与 Agent 共享浏览器会话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Claude Code, Codex, Antigravity, Cursor, GitHub Copilot, OpenCode, and Muse Code in one workspace.
> L4:  Switch agents mid-chat with full context, run multi-agent Orchestrator teams in parallel worktrees, or run local op
> L90:  - **Already have an agent subscription?** Choose **Claude Code**, **Codex**, **Antigravity**, **Cursor**, **GitHub

## 星数曲线

```mermaid
xychart-beta
    title "maziluiosif/oxi 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-07", "2026-12-14", "2026-12-23", "2026-12-24"]
    y-axis "stars" 33 --> 39
    line [34, 36, 37, 38, 37, 37]
```

2026-11-25 34 → 2026-12-24 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `842df3a274fa` · [字段定义](../../DATASET.md)*
