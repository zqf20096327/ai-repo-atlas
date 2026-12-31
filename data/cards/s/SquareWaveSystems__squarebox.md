# SquareWaveSystems/squarebox

⭐ 73 · Shell · MIT · 推送 2026-12-29 · [GitHub](https://github.com/SquareWaveSystems/squarebox) · 组织维护

**给开发者在容器中打包 CLI/TUI 工具与 AI 编码助手的便携环境**

以 Docker/Podman 容器交付的开发终端环境，内置 bat、fzf、lazygit、zellij 等 20 余个 CLI/TUI 工具，并可通过首次运行向导按需安装 Claude Code、Gemini CLI、Codex CLI 等 7 个 AI 编码助手。工作区与凭据存于持久卷，容器重建后保留；提供无人值守运行 agent 时的隔离选项（Docker Sandboxes、agent profile）。一行脚本安装，支持 Linux/macOS/Windows 与 Codespaces。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行安装脚本 + 首次运行向导配置 Git 身份与可选工具
- 内置 7 个可选 AI 编码助手与 herdr 多 agent 复用器
- workspace 与持久卷在容器替换后保留
- 提供无人值守 agent 的隔离方案（Docker Sandboxes / agent profile）

## 适用场景

- 在桌面、服务器或 Codespace 使用同一套终端环境
- 一站式安装多个 AI 编码助手 CLI
- 为无人值守运行的编码 agent 配置隔离与凭据限制

## 场景标签

 · 领域:开发工具/终端环境

## 证据(README 行号)

> L3: **Modern CLI/TUI tools and AI coding assistants in a portable development container.**
> L8: Squarebox is the environment, not a sandbox: it gives you and your AI assistants a

## 星数曲线

```mermaid
xychart-beta
    title "SquareWaveSystems/squarebox 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-12-02 73 → 2026-12-31 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `5bc0bcb301d3` · [字段定义](../../DATASET.md)*
