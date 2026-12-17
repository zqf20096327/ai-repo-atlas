# nixfred/infomarchy

⭐ 150 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/nixfred/infomarchy) · 个人维护

**把 Omarchy 桌面壁纸变成实时 AI 代理会话监控仪表盘**

一个 Omarchy 桌面插件，通过 Quickshell 在 Hyprland 桌面壁纸上绘制可点击的信息面板：从 /proc 检测本机正在运行的 AI 代理（Claude Code、Codex、Grok、Cursor、Ollama 等），显示会话状态、7 天热力图、用量限额、最近任务与机器统计。无需代理端配置；支持点击聚焦对应终端、右键停止僵尸会话、静默会话分组；可选加载本地 Ollama 模型优化会话摘要措辞，但不会自动加载模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 /proc 检测 13 种 AI 代理会话，无需代理端钩子或配置
- 支持 tmux/Herdr/Boomux 多路复用器内点击跳转会话
- STALE 标记与右键停止/终止（二次确认）僵尸会话管理
- 按提供方对静默会话自动分组，配置持久化于 dashboard.json

## 适用场景

- 在一台机器上同时跑多个终端 AI 代理时统一查看状态与耗时
- 发现并清理后台遗留的僵尸 AI 会话
- 查看 7 天使用热力图与订阅限额余量

## 场景标签

 · 领域:桌面工具/开发监控

## 证据(README 行号)

> L7:  Omarchy plugin
> L31: One card per running agent — **Claude Code, Codex, Cursor, Grok, Grok Bot, Gemini, Hermes, opencode, Pi, Oh My Pi, 
> L23: Infomarchy puts all of it on the one surface you always have open and never use: **the wallpaper.** It's not a widg

## 星数曲线

```mermaid
xychart-beta
    title "nixfred/infomarchy 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 136 --> 151
    line [137, 138, 137, 138, 142, 144, 145, 146, 147, 148, 149, 150, 150]
```

2026-11-18 137 → 2026-12-17 150（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f7eaea6123c8` · [字段定义](../../DATASET.md)*
