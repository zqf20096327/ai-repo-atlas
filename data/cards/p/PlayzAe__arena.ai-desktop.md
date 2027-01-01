# PlayzAe/arena.ai-desktop

⭐ 64 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/PlayzAe/arena.ai-desktop) · 个人维护

**面向开发者的 arena.ai 非官方桌面客户端：聊天、模型对战与本地编码 Agent**

arena.ai 的非官方 Electron + React 桌面客户端，底层为 Python 引擎，仅监听本机 127.0.0.1。功能包括：双模型对战与合并回答、Arena Agent（从仓库到 PR 的编码 Agent）、本地终端、对话回溯、113 个插件连接器、定时自动化，并支持使用自己的 API key 或离线模型。提供 Windows 安装包/便携版、Linux AppImage/deb、macOS beta（未经验证）。README 声明其登录方式走浏览器窗口并调用 arena.ai 内部地址，账号可能受限，且不含免费额度之外的绕过手段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模型对战、合并（Merge）与回溯（Rewind）机制
- Arena Agent 本地作用于所选文件夹，可用自选模型，支持 GitHub 私有仓库并开 PR
- 内置终端（PowerShell/CMD/Git Bash/WSL）与定时自动化
- 支持自有 API key 与本地离线模型，与 arena.ai 会话隔离

## 适用场景

- 在本机桌面窗口里使用 arena.ai 的聊天与模型对战功能
- 让编码 Agent 在本地文件夹或 GitHub 仓库上工作并生成 PR
- 每日免费额度用完后改用本地离线模型或自己的 key 继续对话

## 场景标签

`编码 Agent` `聊天机器人` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  An unofficial desktop app for arena.ai. Chat, battle models, build real projects on your own computer,
> L52: - **The agent works on your PC again.** Press Agent and pick a folder. No GitHub account needed. This one uses the 
> L121:     W["Window<br/>Electron + React"] <-->|"127.0.0.1, with a new key on every start"| E["Engine<br/>Python"]

## 星数曲线

```mermaid
xychart-beta
    title "PlayzAe/arena.ai-desktop 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-12-31 64 → 2027-01-01 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3bb2055cfc92` · [字段定义](../../DATASET.md)*
