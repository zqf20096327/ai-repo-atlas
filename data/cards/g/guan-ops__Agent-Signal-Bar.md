# guan-ops/Agent-Signal-Bar

⭐ 75 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/guan-ops/Agent-Signal-Bar) · [官网](https://agentsignalbar.app) · 个人维护 · 中文 README

**给 AI Agent 加状态灯：菜单栏/桌面实时显示 Codex/Claude 运行状态**

macOS 状态栏与桌面悬浮信号灯工具，把本地 AI Agent 活动转为红黄绿信号语言（idle/thinking/working/done/permission/blocked 等状态）。无需 hooks 即可从本地 Codex 会话日志监测 Codex Desktop、CLI/TUI、VS Code、Xcode、IDEA 活动；Claude Code 通过 hooks 上报，另提供 agent-signal CLI 与 JSON 事件适配自定义 Agent。核心监测本地优先，无需账号或后端；提供配额、token 与成本估算视图，支持 17 种货币换算、多语言 UI 与两种视觉样式。当前 GitHub 构建为 ad-hoc 签名，首次启动需绕过 Gatekeeper。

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

- 从本地 Codex 会话日志免 hook 监测多 IDE/CLI 活动
- 11 种状态的红黄绿信号语言，权限/阻塞状态优先聚合
- agent-signal CLI 与通用 JSON 事件适配自定义脚本和 Agent
- Codex 配额、token、成本估算与 17 种货币换算

## 适用场景

- 跑 Codex/Claude 长任务时不用切回终端就能看到是否完成
- Agent 请求权限或报错时状态灯变红提醒及时处理
- 通过 CLI 让自己的脚本/构建流程也上报状态信号

## 场景标签

 · 领域:开发者工具/Agent 状态监控

## 证据(README 行号)

> L23: Agent Signal Bar turns local AI-agent activity into a simple traffic-light language in your macOS menu bar and an o
> L92: - **Local extension points** through Codex hooks, Claude Code hooks, a generic JSON adapter, and the `agent-signal`

## 星数曲线

```mermaid
xychart-beta
    title "guan-ops/Agent-Signal-Bar 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-12", "2026-12-17", "2026-12-28", "2026-12-29"]
    y-axis "stars" 70 --> 76
    line [71, 72, 73, 74, 75, 75]
```

2026-11-30 71 → 2026-12-29 75（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a484bc9f240b` · [字段定义](../../DATASET.md)*
