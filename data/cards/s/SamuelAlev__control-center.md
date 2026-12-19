# SamuelAlev/control-center

⭐ 10 · Dart · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SamuelAlev/control-center) · [官网](https://usectrl.dev/) · 组织维护

**给开发者的集成工作台：管理 AI 编码代理、评审、工单与日程**

开源开发者工作区，将工单（Linear）、代码评审、AI 编码代理、会议记录、流水线与日历整合到同一服务端工作区。每个代理任务在隔离的 Git worktree 中运行，推送与发布类操作需经服务端审批，代理按 propose only / act with approval / act freely 三种档位受限执行，并提供配额、token 用量观测与技能评估编辑器。桌面端提供安装包，网页与手机为同一服务端的客户端；代理是工作区的一部分而非使用前提。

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

- 每个任务隔离 Git worktree，可并行运行并中途接管代理
- 推送/PR 发布等服务端强制的操作审批与沙箱、预算约束
- 代理运行可观测：成本、token 用量、延迟与评估结果
- 支持自托管 cc_server 与 GHCR 容器镜像部署

## 适用场景

- 并行派发多个 AI 编码代理处理不同工单
- 在同一界面完成 PR 评审、讨论与发布
- 会议录音转写并生成决议与待办工单
- 手机远程跟进代理运行并审批操作

## 场景标签

`编码 Agent` `代码审查` `LLM 可观测性` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L16: Bring tickets, code reviews, AI agents, meetings and pipelines together. Control Center
> L166: |**Agent runtimes**|Tool calls and output from the built-in runtime or Claude Code|A prompt and an isolated worktr
> L185: Agents run on the server, or on optional fleet workers that take leased jobs without

## 星数曲线

```mermaid
xychart-beta
    title "SamuelAlev/control-center 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1b8b241d0e9c` · [字段定义](../../DATASET.md)*
