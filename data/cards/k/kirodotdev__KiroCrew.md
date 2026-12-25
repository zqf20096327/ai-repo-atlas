# kirodotdev/KiroCrew

⭐ 5,525 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**面向开发者的本地持续运行的 AI 开发工作区**

Kiro Crew 是一个开源开发工作区，在用户自有硬件上本地或远程运行，跨会话持久保存会话、记忆、调度与任务检查点。它把纠正与任务失败转为持久教训，从重复模式合成可复用技能，从而自我改进。默认 agent 运行在捆绑的 KAS agent 引擎上；支持通过桌面应用、Web 控制台、CLI 及 Slack/Discord 接入，支持无人值守多步任务、定时任务、子代理并行委派，并提供工具审批、OS 沙箱、审计等安全层。提供 macOS/Linux/Windows 桌面包、一键安装脚本、Docker 镜像与源码构建（需 Python 3.12+、Node.js 22.12+）。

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

- 持久会话与跨 Gateway 重启的记忆、检查点保存
- 自我学习（教训持久化）与自我进化（重复模式合成技能）
- 无人值守长任务：规划、执行、验证、重试与断点续跑
- 桌面应用/控制台/CLI/Slack/Discord 多入口共享同一状态

## 适用场景

- 让迁移计划等长任务在无人值守下执行并逐步验证
- 把重复的开发工作模式沉淀为可复用技能
- 通过 Slack/Discord 在不同界面继续同一项工作
- 在自有服务器上以定时任务方式运行 agent 作业

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L139: **Self-learning.** Corrections and task failures become durable lessons.
> L160: |**Long-running tasks**|Give Kiro Crew a task spec and walk away. It plans steps, executes them, validates results

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5041 --> 5569
    line [5085, 5099, 5112, 5125, 5136, 5155, 5188, 5215, 5235, 5242, 5253, 5272, 5296, 5308, 5324, 5335, 5341, 5361, 5381, 5409, 5415, 5428, 5439, 5458, 5487, 5509, 5525]
```

2026-11-26 5,085 → 2026-12-25 5,525（+440）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a3953a7b1b0a` · [字段定义](../../DATASET.md)*
