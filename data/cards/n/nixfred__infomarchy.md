# nixfred/infomarchy

⭐ 152 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nixfred/infomarchy) · 个人维护

**Omarchy 壁纸信息台插件：在桌面展示本机 AI agent 运行状态**

面向 Omarchy（Hyprland + Quickshell）桌面的插件，把壁纸变为信息面板：通过读取 /proc 检测正在运行的 AI agent（Claude Code、Codex、Cursor、Grok、Ollama 等）并逐一生成会话卡片，显示项目、工作目录、pid、运行时长与当前主题摘要；同时提供 7 天使用热力图、用量限额、近期任务与机器资源统计。无需 agent 侧 hook，可对闲置会话做 STALE 标记与手动终止，支持 tmux/Herdr/Boomux 内会话的窗口跳转。依赖 bun 与 Omarchy 环境。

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

- 从 /proc 直接检测 13 种 AI agent 会话，无需配置
- 本地 Ollama 模型可选优化会话摘要措辞（不自动加载模型）
- STALE 闲置会话标记与需二次确认的手动终止
- 支持 tmux/Herdr/Boomux 会话定位与一键跳转终端

## 适用场景

- 在多终端并行使用 Claude Code/Codex/Grok 时一览各 agent 状态
- 查看每周用量限额与 7 天使用热力图
- 清理长时间无响应的后台 agent 会话
- 监控机器 CPU/RAM/GPU 资源占用

## 场景标签

 · 领域:桌面工具/AI agent 监控

## 证据(README 行号)

> L7:  Omarchy plugin
> L31: One card per running agent — **Claude Code, Codex, Cursor, Grok, Grok Bot, Gemini, Hermes, opencode, Pi, Oh My Pi, 

## 星数曲线

```mermaid
xychart-beta
    title "nixfred/infomarchy 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 136 --> 153
    line [137, 138, 142, 144, 145, 146, 147, 148, 149, 150, 151, 152, 152]
```

2026-11-27 137 → 2026-12-26 152（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `25f96fd50a13` · [字段定义](../../DATASET.md)*
