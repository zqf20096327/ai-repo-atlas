# dim-pan/hammock

⭐ 4 · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/dim-pan/hammock) · 个人维护

**自托管常驻 AI agent 指挥中心：Mac/iPhone 管理成批 Claude Code/Codex agent**

开源的常驻 AI agent 指挥中心：每个 agent（基于 Claude Code 与 Codex）在用户自有服务器上获得独立的计算机与浏览器，通过现成 VM 模板在 Hetzner、DigitalOcean、Google Cloud 上部署 workspace。配套 Swift 原生 Mac/iPhone 应用，以工作视图展示每个 agent 的步骤、diff、文件与实时屏幕，支持接管、暂停、重定向与审批，支持 100 个 agent 按 workspace 隔离协作与任务交接。数据保留在用户自己的机器上。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 拥有独立计算机与浏览器，从现成 VM 模板分钟级创建 workspace
- 工作视图而非聊天：步骤、diff、文件、实时屏幕并列，可随时接管
- 面向 agent 编队：按 workspace 隔离，agent 间交接任务，仅在需要决策时通知用户
- Swift 原生 Mac/iOS 应用，支持消息、听写与实时浏览器接管

## 适用场景

- 在自有服务器上同时运行数十至上百个常驻 agent 处理增长、销售、客服等岗位任务
- 从手机查看每个 agent 的执行步骤并随时接管其浏览器
- 为独立开发者/小团队搭建 agent 团队而不把登录凭据交给第三方托管

## 场景标签

`GUI 自动化` `编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Hammock is an open-source command center for always-on AI agents: Claude Code and Codex agents that each get their 
> L49: - **Everything else you'd expect.** A computer and browser for every agent, memory, schedules, approvals, integrati

## 星数曲线

```mermaid
xychart-beta
    title "dim-pan/hammock 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2df6d4796d07` · [字段定义](../../DATASET.md)*
