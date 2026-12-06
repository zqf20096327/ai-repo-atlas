# kirodotdev/KiroCrew

⭐ 5,242 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**面向开发者的持久化本地 agent 工作区，跨会话记忆并自演进**

一个开源开发工作区，运行在用户自己的本地或远程硬件上，由 Gateway 管理会话、记忆、调度、审批与 Apps。多步任务以带检查点的方式无人值守执行，定时任务按计划运行，纠错转化为持久 lesson、重复模式沉淀为可编辑技能。提供桌面应用、Web dashboard、CLI 以及 Slack/Discord 等接入面；默认 agent 后端为 kiro-cli（ACP），需单独安装登录。Apache 2.0 许可，默认开启每日匿名心跳遥测，可在设置或 CLI 关闭。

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

- 持久化会话、记忆、调度与任务检查点，Gateway 重启后可恢复
- 自学习（corrections→lessons）与自演进（重复模式→可编辑技能）
- 无人值守定时任务、子 agent 并行委派、webhook/messaging 事件响应
- 分层安全：工具审批、OS 沙箱、敏感路径检查、审计与策略上限

## 适用场景

- 把迁移计划等多步任务交给 agent 在检查点机制下无人值守执行
- 设置每日定时任务并推送到 Slack/Discord 等消息面
- 让 agent 从纠错与失败中积累 lesson，长期服务同一项目

## 场景标签

`Agent 框架` `编码 Agent` `Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L181: The Gateway separates where the agent runs from where you work. Each
> L183: selected `agent.acp_backend`; depending on that harness and workload, the

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 4499 --> 5309
    line [4566, 4834, 4878, 4897, 4920, 4933, 4942, 4948, 4958, 4974, 4986, 5006, 5020, 5026, 5038, 5059, 5085, 5099, 5112, 5125, 5136, 5155, 5188, 5215, 5235, 5242]
```

2026-11-06 4,566 → 2026-12-06 5,242（+676）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `50b8506e5c6c` · [字段定义](../../DATASET.md)*
