# nixfred/infomarchy

⭐ 151 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nixfred/infomarchy) · 个人维护

**把桌面壁纸变成实时展示各 AI agent 运行状态的仪表盘**

面向 Omarchy（Arch/Hyprland）桌面的 Quickshell 插件：在壁纸上实时绘制机器上正在运行的 AI agent 状态。通过读取 /proc 检测 Claude Code、Codex、Cursor、Grok、Gemini、aider、Ollama 等十余种 agent，无需 agent 侧配置；每张卡片显示项目、目录、运行时长、pid，并从会话请求摘要生成主题（可选由本地 Ollama 模型润色措辞）。另提供 7 天热力图、用量限额、近期任务与机器统计，主题驱动渲染，支持 SUPER+I 隐藏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 /proc 直接检测 13 种 agent 会话，无需 agent 侧钩子或配置
- 每卡片显示当前主题摘要，可由本地 Ollama 模型润色且不阻塞刷新
- STALE 会话标记与右键停止/终止（需二次确认）
- 按提供方对静默会话分组，状态持久化于 dashboard.json

## 适用场景

- 一台机器同时跑多个 AI agent 时统一查看运行状态与耗时
- 发现长期挂起的僵尸会话并安全停止
- 关注每周用量限额是否接近上限

## 场景标签

 · 领域:Linux 桌面工具/agent 运行监控

## 证据(README 行号)

> L7:  Omarchy plugin
> L23: Infomarchy puts all of it on the one surface you always have open and never use: **the wallpaper.** It's not a widg
> L31: One card per running agent — **Claude Code, Codex, Cursor, Grok, Grok Bot, Gemini, Hermes, opencode, Pi, Oh My Pi, 

## 星数曲线

```mermaid
xychart-beta
    title "nixfred/infomarchy 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-20"]
    y-axis "stars" 136 --> 152
    line [138, 137, 138, 142, 144, 145, 146, 147, 148, 149, 150, 151, 151]
```

2026-11-21 138 → 2026-12-20 151（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0ce8b960ecb3` · [字段定义](../../DATASET.md)*
