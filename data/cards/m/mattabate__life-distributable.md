# mattabate/life-distributable

⭐ 506 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/mattabate/life-distributable) · [官网](https://lifedistributable.com/) · 个人维护

**自托管的 AI agent 团队，帮你规划与执行个人目标**

基于 Claude Code 构建的自托管多 agent 系统：在一台常开的 Mac/Linux 机器上运行一组长期会话的 agent（如 chief of staff、CTO 等角色），通过私有 Tailscale VPN 从 iPhone、桌面或 Web 应用交互。agent 之间按角色传递任务，用卡片而非聊天流呈现待办与审批；花钱、发消息、删文件等操作需用户带 decider code 审批。agent 维护自身代码，可按提示修改前后端。部署约 2 小时，需 Claude 订阅（$20–200/月），iPhone/桌面应用需 Apple Developer 会员（$99/年）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个长会话 agent 按角色分工并在任务间互相传递
- 审批门机制：花钱/删除/对外联系类操作需用户 decider code 批准
- 数据仅经私有 Tailscale 网络访问，无公网端口
- agent 自维护代码，可按一条提示修改应用界面或数据源

## 适用场景

- 规划每周日程并让 agent 跟进执行
- 跟踪支出并按既定投资计划执行
- 让 agent 提醒并协助处理健康与待办事务
- 推进副业项目或运营个人受众

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted swarm of AI agents, with apps on iPhone, Mac and web.**
> L7: *life* is a self-hosted team of AI agents built on [Claude Code][claude-code].
> L83: - **Roles.** Each agent is a long-running Claude Code session with a role, like chief of staff or CTO. They pass ta

## 星数曲线

```mermaid
xychart-beta
    title "mattabate/life-distributable 星数(近 26 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 368 --> 518
    line [380, 385, 393, 401, 409, 416, 423, 429, 435, 441, 445, 447, 455, 468, 469, 470, 469, 474, 477, 484, 489, 490, 496, 497, 501, 506]
```

2026-11-11 380 → 2026-12-10 506（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `48134646382e` · [字段定义](../../DATASET.md)*
