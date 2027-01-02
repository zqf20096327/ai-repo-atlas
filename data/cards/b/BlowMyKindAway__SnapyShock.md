# BlowMyKindAway/SnapyShock

⭐ 7 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/BlowMyKindAway/SnapyShock) · [官网](https://saux.si) · 个人维护

**桌面/Web/移动端 AI 编码工作区，托管并调度 agent 工作**

基于 OpenChamber（MIT）构建的 AI 编码工作区，覆盖桌面、Web、VS Code 与移动端形态。功能包括：关闭窗口后仍持续运行的 agent、定时任务与终端，会话目标校验，将同一任务并行分发给多个模型并合并结果，按计划/PR/webhook 触发工作流，diff 分步走读，应用预览与元素检查，以及通过 QR 码配对的端到端加密远程访问。桌面提供安装包，开发与 Web 服务模式需 Node.js 24.14+、Bun 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台运行：agent、计划任务与终端在关闭窗口后持续运行
- 多运行与融合：同一任务并行分发给多个模型并合并结果
- 按计划、PR 或 webhook（GitHub/GitLab/Linear/Sentry/Stripe/Slack）触发工作流
- QR 码配对的端到端加密远程访问与移动端连接

## 适用场景

- 在桌面或手机上远程启动和跟进 agent 编码任务
- 定时或由 PR/webhook 自动触发 agent 工作流
- 将同一任务分发给多个模型并挑选合并结果

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **SnapyShock** is an AI coding workspace for desktop, web, VS Code and mobile. Start agent work, follow live diffs,
> L18: |**Background Operations**|Agents, schedules, and terminals keep running even after you close the desktop window.|

## 星数曲线

```mermaid
xychart-beta
    title "BlowMyKindAway/SnapyShock 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-21", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-16 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c82dac9491b6` · [字段定义](../../DATASET.md)*
