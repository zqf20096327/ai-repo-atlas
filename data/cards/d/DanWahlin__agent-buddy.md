# DanWahlin/agent-buddy

⭐ 75 · TypeScript · MIT · 推送 2026-11-05 · [GitHub](https://github.com/DanWahlin/agent-buddy) · [官网](https://getagentbuddy.com) · 个人维护

**把 ESP32 小屏变成显示 AI 编码代理状态的桌面伴侣**

Agent Buddy 将 Waveshare ESP32-S3 触摸屏设备（或桌面透明窗口应用）变成一个动画角色，通过各编码代理的 lifecycle hooks 读取 GitHub Copilot、Claude Code、Codex、Grok Build、Hermes Agent、OpenClaw 的工作状态，以 Idle/Working/Needs attention/Complete 等动画与代理徽标显示，并展示 AI credits 与 token 用量。全部本地运行，无云服务与账号；支持 USB 或本地 Wi-Fi 连接，桌面应用可一键安装固件与配置 hooks，也可用 Python flash.py 与 Node.js 伴生服务手动部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 6 个编码代理的 lifecycle hooks 并合并为统一状态动画
- 支持 Waveshare ESP32-S3 AMOLED/LCD 多款板型固件安装
- 无云服务、无账号，全部本地运行（USB 或本地 Wi-Fi）
- 桌面应用自动安装代理 hooks，可换装自定义角色

## 适用场景

- 让硬件小屏实时显示 AI 编码代理是否在等我审批
- 不用盯着终端也能知道代理何时完成任务
- 在没有设备时用桌面透明窗口获得同样的状态动画

## 场景标签

 · 领域:开发者工具/硬件伴侣

## 证据(README 行号)

> L36: - **Agent-aware states:** Working, Needs attention, and Complete animations driven
> L63:     A["AI agents<br/>Copilot, Claude, Codex,<br/>Grok, Hermes, OpenClaw"] -- lifecycle hooks --> D["Companion servi
> L70: 2. **Hooks** in each agent's config report events such as "started a tool",

## 星数曲线

```mermaid
xychart-beta
    title "DanWahlin/agent-buddy 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-20", "2026-11-28", "2026-11-29"]
    y-axis "stars" 61 --> 76
    line [63, 64, 65, 66, 62, 71, 72, 73, 74, 75, 75]
```

2026-10-27 63 → 2026-11-29 75（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `43ab0b0c8de4` · [字段定义](../../DATASET.md)*
