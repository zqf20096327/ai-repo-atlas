# qingshan/dotfiles

⭐ 16 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/qingshan/dotfiles) · 个人维护

**macOS/Linux 开发环境 dotfiles 配置仓库，含 AI CLI 工具安装**

作者个人 dotfiles 仓库，通过 git clone 加 make 命令在 macOS 和 Linux 上部署开发环境。覆盖桌面（macOS、Omarchy/Hyprland）、多语言开发环境（Rust/Python/Java/Node/Go，经 mise/uv 管理）、三种 shell（bash/zsh/fish）、终端（alacritty/rex/tmux）、SSH、容器工具与笔记工具（zk/Obsidian）。AI 部分为 `make ai` 安装 Claude Code、GitHub Copilot、OpenAI Codex、Grok Build、Muse Code 五个 CLI 工具，rex 作为 AI agent 终端使用。Linux 下可用 Docker 构建 Debian 镜像测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 make 命令部署 macOS/Linux 开发环境
- make ai 安装五个 AI 编码 CLI 工具
- rex 终端可作 AI agent 终端与快速终端
- 支持服务器/VM/容器等多种用途场景

## 适用场景

- 在新的 macOS 或 Linux 机器上快速搭建个人开发环境
- 统一配置 fish/zsh/tmux/alacritty 等终端工具链
- 一键安装常用的 AI 编码 CLI 工具
- 在 Docker 容器中验证 dotfiles 配置

## 场景标签

 · 领域:开发工具/环境配置

## 证据(README 行号)

> L21: For AI CLI tools, run:
> L110: - rex works as AI agent terminal.

## 星数曲线

```mermaid
xychart-beta
    title "qingshan/dotfiles 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-29 16 → 2026-12-28 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a182d0903cbb` · [字段定义](../../DATASET.md)*
