# rsnk96/Ubuntu-Setup-Scripts

⭐ 143 · JavaScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/rsnk96/Ubuntu-Setup-Scripts) · 个人维护

**为数据科学/AI 工作站快速配置 Ubuntu 的脚本集**

一组按文件名顺序执行的 Ubuntu 环境搭建脚本：脚本一安装 Zsh+Zim、aria2、Anaconda Python、Docker、NVIDIA 驱动（检测到 GPU 时）、Neovim/LazyVim 等；脚本二安装 VS Code、Cursor、浏览器、GitHub/GitLab CLI、xhisper 语音转录等常用软件，并配置别名、tmux 与 GNOME 快捷键。经 CI 在 Ubuntu 24.04/26.04 LTS 验证，另含 coding-setup 子目录构建 Agent 工作站层（CLIProxy、T3 Code、Tailscale）。面向数据科学与 AI 方向的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 顺序执行两个脚本完成系统级环境配置，CI 验证 Ubuntu 24.04/26.04 LTS
- 自动安装 NVIDIA 驱动与 Nvidia Container Toolkit（检测到 GPU 时）
- 默认 Python 切换为 Anaconda，shell 切换为 Zsh+Zim
- xhisper 语音转录与自动编辑走 Groq API，需自行导出 API key

## 适用场景

- 重装 Ubuntu 后快速恢复数据科学/深度学习开发环境
- 为多用户机器统一配置 conda、zsh 等基础工具
- 搭建带语音转录与远程桌面的 Agent 工作站

## 场景标签

 · 领域:开发环境/系统工具

## 证据(README 行号)

> L4: These are the scripts that I use to set my Ubuntu up as quick as possible. Feel free to fork it and create your own 
> L18: * `1-BasicSetUp.sh` - Sets up terminal configuration (Zsh + Zim), download accelerator (aria2), Anaconda Python, sh
> L17: The agent workstation (CLIProxy, the quota console, T3 Code, and Tailscale) is a separate layer. After the two scri

## 星数曲线

```mermaid
xychart-beta
    title "rsnk96/Ubuntu-Setup-Scripts 星数(近 2 点)"
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 142 --> 144
    line [143, 143]
```

2026-11-02 143 → 2026-12-05 143（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `334fae7f64e2` · [字段定义](../../DATASET.md)*
