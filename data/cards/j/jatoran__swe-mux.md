# jatoran/swe-mux

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/jatoran/swe-mux) · [官网](https://swemux.dev) · 个人维护 · 中文 README

**移动优先的多 Agent 会话终端复用器**

在本地机器的真实终端中运行 Claude Code、Codex、pi、oh-my-pi、opencode 等任意 agent CLI 或 shell，为各 agent 提供统一按键与控制，并将整个工作区（终端、审批、diff 审查、项目笔记、语音）通过自有 Tailscale 网络推送到手机上的 Web 应用。附带会话状态侧栏、账户配额窗口追踪、进程归属与终止树、dev server 预览代理等。Apache-2.0，无账号、中继或遥测；agent CLI 需自行安装登录，swe-mux 不代理它们。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机以 Web 应用形式运行与桌面一致的工作区，经自有 Tailscale 网络连接，无中继
- 各被识别 agent 共享统一按键与控制，会话可恢复、分支、重启
- 本地语音对话模式（faster-whisper 或 Windows Speech Recognition，无云语音路径）
- 账户 5 小时/每周配额窗口追踪与一键切换登录

## 适用场景

- 在手机上审批、回复或继续桌面上的 agent 会话
- 多个项目并行开多个 Claude Code/Codex 会话时统一管理
- 免手操作：用唤醒词加口令驱使 agent 启动、打断或朗读回复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: swe-mux runs Claude Code, Codex, pi, oh-my-pi, opencode or any shell in real terminals on your own machine, with the
> L102: - At least one agent CLI, already installed and logged in. swe-mux does not install, manage, or proxy them.
> L5: **A terminal multiplexer for all your agent sessions, highly optimized for mobile use.**

## 星数曲线

```mermaid
xychart-beta
    title "jatoran/swe-mux 星数(近 12 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-30", "2026-12-07", "2026-12-09"]
    y-axis "stars" 34 --> 46
    line [35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 45]
```

2026-11-10 35 → 2026-12-09 45（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `40d91af43d89` · [字段定义](../../DATASET.md)*
