# guan-ops/Agent-Signal-Bar

⭐ 72 · Swift · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/guan-ops/Agent-Signal-Bar) · [官网](https://agentsignalbar.app) · 个人维护

**菜单栏与桌面信号灯：显示本机 AI Agent 运行状态**

macOS 桌面应用（DMG 安装包，另可源码构建），把本地 AI Agent 的活动转为红黄绿信号语言：菜单栏信号与可拖拽的桌面悬浮灯。核心机制是从已知本地 Codex 会话日志无 hook 检测活动，覆盖 Desktop/CLI/VS Code/Xcode/IDEA；可选 hooks、捆绑 CLI 与通用 JSON 适配器接入 Claude Code、脚本与自定义 Agent。权限/失败等状态优先聚合，配额与 token 视图估算成本；本地优先，无需本产品后端账户，可选账户功能直连 OpenAI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从本地 Codex 会话日志实现免 hook 的活动监控
- 红黄绿信号语言，权限/阻塞/失败状态优先于普通事件
- 本地扩展点：Codex/Claude Code hooks、通用 JSON 适配器、agent-signal CLI
- 配额、token、成本估算视图，支持 17 种货币换算

## 适用场景

- 不切回终端即可知道 Agent 是否在思考、工作或已完成
- 及时看到 Agent 的权限请求与失败告警
- 查看 Codex 配额、token 用量与成本估算
- 用自己的脚本或自定义 Agent 上报状态到信号灯

## 场景标签

 · 领域:开发者工具/桌面应用

## 证据(README 行号)

> L23: Agent Signal Bar turns local AI-agent activity into a simple traffic-light language in your macOS menu bar and an o
> L114: |Codex Desktop, CLI/TUI, VS Code, Xcode, and IDEA|Known local Codex session logs; optional hooks|Hook-free activit

## 星数曲线

```mermaid
xychart-beta
    title "guan-ops/Agent-Signal-Bar 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-11", "2026-11-19", "2026-12-03", "2026-12-04"]
    y-axis "stars" 70 --> 73
    line [71, 72, 71, 72, 72]
```

2026-11-01 71 → 2026-12-04 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `43fe57109106` · [字段定义](../../DATASET.md)*
