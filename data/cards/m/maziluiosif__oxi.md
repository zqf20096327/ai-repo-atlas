# maziluiosif/oxi

⭐ 37 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/maziluiosif/oxi) · [官网](https://maziluiosif.github.io/oxi/) · 个人维护

**统一使用多个编码 agent 订阅的 Rust 桌面客户端**

面向开发者的原生 Rust 桌面应用，将 Claude Code、Codex、Cursor、GitHub Copilot 等编码 agent 接入同一工作区：对话中途切换 agent 并保留上下文，Orchestrator 在隔离 git worktree 中并行调度多 agent 团队，支持本地 GGUF 模型、内置浏览器、55+ MCP 连接器、diff 编辑器与文档查看器。单二进制分发，覆盖 macOS/Linux/Windows/Android。限制：构建需 Rust 1.92+ 与 C/C++ 工具链，macOS 安装包未经 Apple 公证。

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

- 同一对话中切换编码 agent 并携带完整上下文
- Orchestrator 多 agent 团队在隔离 git worktree 并行工作并合并回提交前变更
- 内置 llama-server 安装与 GGUF 模型下载运行，兼容 LM Studio/Ollama/llama.cpp 连接
- 55+ MCP 连接器一键接入（Gmail、Google Drive、Slack、GitHub 等）

## 适用场景

- 在已有多个编码 agent 订阅时统一到一处使用
- 把大任务拆给多个 agent 并行处理后统一审查合并
- 本地运行开源模型进行离线编码辅助

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Claude Code, Codex, Antigravity, Cursor, GitHub Copilot, OpenCode, and Muse Code in one workspace.
> L108:  Any provider, or all of them. Claude Code and Codex run directly on their native CLIs; Antigravity (<code>agy acp

## 星数曲线

```mermaid
xychart-beta
    title "maziluiosif/oxi 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-07", "2026-12-14", "2026-12-23", "2026-12-28"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 37, 37]
```

2026-11-29 36 → 2026-12-28 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8fecafd4f6c6` · [字段定义](../../DATASET.md)*
