# nixfred/infomarchy

⭐ 150 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/nixfred/infomarchy) · 个人维护

**把 Linux 壁纸变成显示本机 AI agent 会话的信息面板**

Omarchy（Hyprland/Quickshell）插件，将桌面壁纸变为信息面板：从 /proc 检测本机运行的 AI agent（Claude Code、Codex、Cursor、Grok、Ollama 等），每 agent 一张卡片，显示项目、时长、pid、当前话题摘要；另有 7 天使用热力图、用量限额、近期任务与机器统计。无需 agent 侧 hook，主题跟随当前桌面；点击卡片可聚焦对应终端或复用器窗口，支持 STALE 会话的停止/结束操作。技术栈为 bun + Quickshell，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 /proc 检测 13 种 AI agent 会话，无需 agent 侧配置
- 卡片显示项目、目录、运行时长、pid 与会话话题摘要
- 支持 Claude Code 后台会话的 stop/attach 与 tmux/Herdr/Boomux 内跳转
- 7 天热力图、用量限额、近期任务与机器统计卡片

## 适用场景

- 在一台机器上并行跑多个 AI 编码 agent，想一眼看到谁在干活
- 监控本周用量限额是否接近上限
- 发现并清理长时间闲置的后台 agent 会话

## 场景标签

 · 领域:桌面工具/开发效率

## 证据(README 行号)

> L7:  Omarchy plugin
> L31: One card per running agent — **Claude Code, Codex, Cursor, Grok, Grok Bot, Gemini, Hermes, opencode, Pi, Oh My Pi, 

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e14d93730a18` · [字段定义](../../DATASET.md)*
