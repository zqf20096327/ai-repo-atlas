# openchamber/openchamber

⭐ 13,767 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/openchamber/openchamber) · [官网](https://openchamber.dev/) · 组织维护 · 中文 README

**为开发者提供的 AI 编码 Agent 工作区：启动、跟踪、审查并交付 Agent 工作**

基于 OpenCode AI Agent 的开源工作区，覆盖桌面、Web/PWA、VS Code 与移动端。核心机制包括：Session Goals 让 Agent 每轮检查结果并持续推进到目标完成；Multi-run 将同一任务发给最多五个模型并行会话并可 Fusion 合并结果；Changes Walkthrough 将大 diff 转为分步讲解；Preview 将应用界面元素截图与浏览器错误回传给 Agent；支持从 GitHub issue/PR 启动会话；跨设备通过 QR 配对与端到端加密的 Private Relay 访问，另有定时任务与成本/用量统计。依赖 OpenCode 运行时（桌面与 CLI/Web 已捆绑），CLI 方式需 Node.js 24.14+，采用 MIT 许可。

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

- Session Goals 机制使 Agent 持续工作至目标完成或受限
- Multi-run 最多五个模型并行会话，Fusion 合并各结果
- 跨桌面/Web/VS Code/iOS/Android 同步项目与会话
- QR 配对 + Private Relay 端到端加密远程访问

## 适用场景

- 远程在手机上检查并推进服务器上的 Agent 编码任务
- 同一任务跑多个模型对比结果后择优或合并
- 从 GitHub issue 直接触发会话并回推失败检查结果
- 定时以 cron 计划运行提示词处理周期性工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: **OpenChamber is an open-source workspace for running and reviewing AI coding work on desktop, web, VS Code, and mo
> L170: OpenChamber uses OpenCode to run coding agents. We chose it because it is open source, has a solid API, and is eas
> L117: Requires Node.js 24.14+. CLI/Web bundles the matching OpenCode server (no separate OpenCode installation required)

## 星数曲线

```mermaid
xychart-beta
    title "openchamber/openchamber 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 12939 --> 13842
    line [13014, 13036, 13068, 13103, 13135, 13164, 13205, 13273, 13308, 13336, 13365, 13394, 13425, 13466, 13495, 13515, 13531, 13556, 13589, 13644, 13676, 13688, 13707, 13720, 13747, 13767]
```

2026-11-18 13,014 → 2026-12-17 13,767（+753）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e8acd46be226` · [字段定义](../../DATASET.md)*
