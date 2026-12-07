# DanWahlin/agent-buddy

⭐ 77 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/DanWahlin/agent-buddy) · [官网](https://getagentbuddy.com) · 个人维护

**把 ESP32 小设备或桌面窗口变成 AI 编程 agent 的状态桌宠**

Agent Buddy 是一个动画桌面伴侣：通过读取各编程 agent 的生命周期钩子（启动工具、等待批准、完成等事件），在 Waveshare ESP32-S3 触屏设备或桌面透明窗口中显示对应角色的动画状态与 agent 徽章。支持六个 agent（GitHub Copilot、Claude Code、Codex、Grok Build、Hermes Agent、OpenClaw），全部本地运行、无云服务与账号。安装途径：桌面应用（macOS/Windows/Linux 安装包）、flash.py 刷固件、或克隆仓库用 npm 运行后台伴随服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 agent 生命周期钩子驱动 Working/Needs attention/Complete 三种状态动画
- 支持六个编程 agent，各 agent 有独立徽章，可显示 Copilot AI credits 与 token 用量
- ESP32 设备或纯桌面应用两种运行形态，USB 或本地 Wi-Fi 连接
- 可换装角色（Copilot/Blobby/Claude/Grok 等），本地网页设置界面

## 适用场景

- 使用多个 AI 编程 agent 时，一眼看出哪个在干活、哪个在等我批准
- 把 ESP32 做成桌面状态摆件，不用切窗口就能看到 agent 进展
- 完全本地化部署，不想要云服务或订阅

## 场景标签

 · 领域:开发者工具/硬件伴侣

## 证据(README 行号)

> L12: and turns it into a character that reacts to your AI coding agents. When GitHub Copilot,
> L36: - **Agent-aware states:** Working, Needs attention, and Complete animations driven
> L70: 2. **Hooks** in each agent's config report events such as "started a tool",

## 星数曲线

```mermaid
xychart-beta
    title "DanWahlin/agent-buddy 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-20", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 61 --> 78
    line [62, 71, 72, 73, 74, 75, 76, 77, 77]
```

2026-11-07 62 → 2026-12-07 77（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `952b098cec69` · [字段定义](../../DATASET.md)*
