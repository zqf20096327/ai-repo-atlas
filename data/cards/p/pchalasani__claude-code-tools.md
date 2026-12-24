# pchalasani/claude-code-tools

⭐ 2,045 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pchalasani/claude-code-tools) · 个人维护

**为 Claude Code 等 CLI 编码 agent 提供的生产力工具集**

面向 Claude Code 与 Codex-CLI 等 CLI 编码 agent 的工具集合，包含 CLI 工具、skills、agents、hooks 和 plugins，以 PyPI 包发布并支持通过 npx 的 skills 命令安装（可按单技能或全局安装）。功能模块覆盖 aichat、voxtype 语音、tmux-cli/amux 多路终端、agent-tunnel、statusline、session repair、Google Docs/Sheets 集成、本地 LLM 接入、Claude 与 Codex 会话移植等。多数 skills 可在任意 agent 中使用，少数仅限 Claude Code 和 Codex；依赖 Node.js 22.20+ 供 npx 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CLI 工具、skills、agents、hooks、plugins 五类组件
- 一条 npx skills add 命令安装技能，支持单技能与全局安装
- 包含 Claude 与 Codex 会话移植（session porting）工具
- 覆盖本地 LLM 接入与替代 LLM provider 的集成文档

## 适用场景

- 为 Claude Code 或 Codex-CLI 的工作流添加技能与插件
- 在终端中管理多个 agent 会话与并行 Codex worker
- 在 coding agent 中集成本地 LLM 或替代 provider
- 在 Claude Code 与 Codex 之间移植会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: CLI tools, skills, agents, hooks, and plugins for enhancing productivity with Claude Code and other coding agents.
> L20: Skills install with one command (`-s` picks one skill, `-g` installs for
> L21: every project). Most work in any agent; a few are Claude Code and Codex

## 星数曲线

```mermaid
xychart-beta
    title "pchalasani/claude-code-tools 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2039 --> 2048
    line [2040, 2041, 2042, 2043, 2044, 2045, 2047, 2046, 2045, 2045]
```

2026-11-25 2,040 → 2026-12-24 2,045（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f50246cf9d7b` · [字段定义](../../DATASET.md)*
