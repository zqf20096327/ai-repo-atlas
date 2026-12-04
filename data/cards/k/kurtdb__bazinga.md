# kurtdb/bazinga

⭐ 3 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/kurtdb/bazinga) · 个人维护

**面向编码 agent 的轻量桌面 IDE：运行、审查与把关**

Electron 桌面应用，围绕编码 agent 的运行与监督组织：为 Claude Code、Copilot CLI、Codex CLI、Gemini CLI、Aider 等提供真实终端，每个 agent 在独立 git worktree 与分支中并行运行；提供 Monaco diff 审查（支持 per-hunk stage/revert 与语义差异摘要）、覆盖 JS/TS/Python/Java/Go/Rust/C# 的质量门（lint/类型/测试/安全扫描）面板，以及 YAML 工作流编排、记分卡、会话回放、合并守卫与 CI 集成。支持通过 Ollama 等接入本地模型。Windows/macOS/Linux 提供，需 npm 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行运行，各自在独立 git worktree 与分支，可独立审查/合并/丢弃
- 质量门面板覆盖 lint、类型、测试、安全扫描与重复代码检测
- 合并守卫与 CI 集成（bazinga guard 支持 PR 评论）
- 通过 Ollama 或 OpenAI 风格服务器接入本地模型，含小模型工具调用修复助手

## 适用场景

- 同时驱动多个编码 agent 并比较、挑选最佳产出
- 对 agent 的代码改动做 diff 审查与质量门把关
- 通过工作流串联 agent 运行、审批与自动合并
- 用本地模型运行编码 agent 任务

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: A small Electron app for working **with** coding agents instead of typing all the code yourself.
> L10: - Real terminals for Claude Code, GitHub Copilot CLI, OpenAI Codex CLI, Google Gemini CLI and Aider (pty via xterm.
> L34: - Plug in Ollama (or any OpenAI-style server) through the normal agent mechanism — presets, remote servers, per-mod

## 星数曲线

```mermaid
xychart-beta
    title "kurtdb/bazinga 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a8c88bae12b7` · [字段定义](../../DATASET.md)*
