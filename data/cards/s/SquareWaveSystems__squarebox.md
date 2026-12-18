# SquareWaveSystems/squarebox

⭐ 73 · Shell · MIT · 推送 2026-12-15 · [GitHub](https://github.com/SquareWaveSystems/squarebox) · 组织维护

**打包 CLI/TUI 工具与 AI 编码助手的便携开发容器**

一个容器化终端开发环境：在同一容器内预装 bat/fzf/ripgrep/lazygit 等一批 CLI/TUI 工具，以及 Claude Code、Gemini CLI、Codex CLI 等多个 AI 编码助手，可选安装文本编辑器、shell 与多语言 SDK。通过一键脚本安装，依赖 Docker 或 Podman 与 Git；workspace 与持久化 volume 使代码、凭据、助手数据在容器重建后保留；支持服务器/NAS 部署、Dev Containers 与 Codespaces，提供卸载与重建更新命令。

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

- 一键安装脚本（Linux/macOS/Git Bash 与 PowerShell），首次登录向导配置 Git 身份与可选工具
- 预装约 20 个 CLI 工具与多类 TUI 工具、终端复用器、编辑器
- 可选安装 7 个 AI 编码助手，含多 agent 复用器 herdr
- workspace 与 squarebox-home 持久卷，容器替换后数据保留

## 适用场景

- 在桌面、服务器或 Codespace 中获得一致的终端开发环境
- 在容器内同时使用多个 AI 编码 CLI 助手
- 在 NAS 或服务器上部署持久化开发容器

## 场景标签

 · 领域:开发者工具/容器化开发环境

## 证据(README 行号)

> L3: **Modern CLI/TUI tools and AI coding assistants in a portable development container.**
> L84: ### AI Coding Assistants
> L88: |Claude Code|AI coding assistant|

## 星数曲线

```mermaid
xychart-beta
    title "SquareWaveSystems/squarebox 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-11-19 73 → 2026-12-18 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `76be48978741` · [字段定义](../../DATASET.md)*
