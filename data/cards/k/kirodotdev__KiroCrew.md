# kirodotdev/KiroCrew

⭐ 5,415 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**可持续运行的本地 agent 开发工作区：任务跨会话延续并自我改进**

一个可在本地或远程硬件上持续运行的 agent 工作区，提供持久会话、记忆、定时任务与无人值守执行。关键机制包括：把纠错与失败转化为可持久化的 lessons、从重复模式合成可编辑的 skills、以检查点方式恢复长任务、通过子代理并行分工。Gateway 与前端分离，桌面应用/Web 仪表盘/CLI/Slack/Discord 均可接入；工具审批、OS 沙箱、敏感路径检查等构成多层安全控制。默认代理引擎为 KAS 或 kiro-cli 中继，桌面安装包覆盖 macOS/Linux/Windows，也可用 Docker 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久会话、记忆与任务检查点跨 Gateway 重启保留
- 自我学习：纠错与任务失败转为 durable lessons（支持 repo 作用域）
- 自我演化：重复模式合成为可检视、可编辑的 skills
- 无人值守：定时任务、webhook 触发与子代理并行委派

## 适用场景

- 提交迁移计划等多步骤开发任务，中断后从检查点续跑
- 每天定时汇总待 review 的工作并推送到指定渠道
- 把反复出现的工作流程沉淀为可复用 skill
- 从桌面端开始、在 Slack/Discord 继续同一工作

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L130: Most agent sessions end when the chat closes. Kiro Crew runs continuously on
> L158: |**Long-running tasks**|Give Kiro Crew a task spec and walk away. It plans steps, executes them, validates results

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4966 --> 5455
    line [5006, 5020, 5026, 5038, 5059, 5085, 5099, 5112, 5125, 5136, 5155, 5188, 5215, 5235, 5242, 5253, 5272, 5296, 5308, 5324, 5335, 5341, 5361, 5381, 5409, 5415]
```

2026-11-20 5,006 → 2026-12-19 5,415（+409）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1c2ced3c3cfd` · [字段定义](../../DATASET.md)*
