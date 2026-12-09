# guan-ops/Agent-Signal-Bar

⭐ 72 · Swift · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/guan-ops/Agent-Signal-Bar) · [官网](https://agentsignalbar.app) · 个人维护

**给开发者的本地 AI Agent 状态信号灯（macOS）**

将本地 AI Agent 活动转换为菜单栏红绿灯与桌面悬浮信号的 macOS 应用：自动读取本地 Codex 会话日志实现免钩子的活动监控，Claude Code、脚本与自定义 Agent 可通过 hooks、内置 CLI 或 JSON 事件上报状态；权限/阻塞/失败状态优先显示，并提供 Codex 配额、token 用量与成本估算视图。核心监控基于本地日志，无需账号或后端；应用当前为 ad-hoc 签名未经公证。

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

- 免钩子自动监控 Codex（Desktop/CLI/VS Code/Xcode/IDEA）
- 通过 Claude Code hooks、CLI 与 JSON 事件接入自定义 Agent
- 红黄绿信号语言，权限/失败状态优先聚合
- 本地优先，核心监控不需账号或后端

## 适用场景

- 不切回终端即可知道 Agent 是否完成或被阻塞
- 在权限请求或失败时及时介入
- 查看 Codex 配额、token 用量与成本估算

## 场景标签

 · 领域:开发者工具/AI Agent 监控

## 证据(README 行号)

> L23: Agent Signal Bar turns local AI-agent activity into a simple traffic-light language in your macOS menu bar and an o
> L90: - **Local extension points** through Codex hooks, Claude Code hooks, a generic JSON adapter, and the `agent-signal`
> L110: ## Integrations

## 星数曲线

```mermaid
xychart-beta
    title "guan-ops/Agent-Signal-Bar 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-19", "2026-12-03", "2026-12-09"]
    y-axis "stars" 70 --> 73
    line [71, 72, 71, 72, 72]
```

2026-11-10 71 → 2026-12-09 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `edbbf60ee834` · [字段定义](../../DATASET.md)*
