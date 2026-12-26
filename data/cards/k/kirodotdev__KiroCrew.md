# kirodotdev/KiroCrew

⭐ 5,540 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**给开发者的持久化本地 agent 工作区：跨会话记忆并自主运行任务**

一个开源的开发工作区，可本地或远程运行在用户自己的硬件上，通过 Gateway 管理会话、记忆、调度、审批与应用。多步任务可无人值守执行，支持计划、校验、重试与检查点恢复；错误与修正沉淀为可编辑的 lessons 与 skills，实现跨会话自我改进。提供桌面应用（macOS/Windows/Linux）、Web 仪表盘、CLI 及 Slack/Discord 连接入口，支持子 agent 并行委派、MCP 工具扩展与 OS 沙箱等安全控制。默认 agent 运行在自带的 KAS 引擎上，通过 Kiro 登录或 API key 认证。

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

- 持久化会话与记忆：重启后恢复，支持搜索历史会话与上下文延续
- 自我改进机制：corrections/failures 转为 lessons，重复模式合成为可编辑 skills
- 无人值守的定时任务与调度，可不带模型调用运行确定性脚本
- 多入口：桌面应用、Web 仪表盘、CLI、Slack/Discord，共享同一 Gateway 状态

## 适用场景

- 无人值守地跑迁移计划等多步开发任务并在检查点校验
- 设置定时作业（如每个工作日 9 点汇总待评审工作）
- 让子 agent 并行调研多个方案并汇总权衡
- 通过 Slack/Discord 在不同入口继续同一个开发会话

## 场景标签

`编码 Agent` `Agent 记忆` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L39: always-on servers, or a build from source. The default agent runs on KAS,
> L182:     A["Agent sessions<br/>ACP runtime · selected harness · MCP tools · models"]

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5055 --> 5584
    line [5099, 5112, 5125, 5136, 5155, 5188, 5215, 5235, 5242, 5253, 5272, 5296, 5308, 5324, 5335, 5341, 5361, 5381, 5409, 5415, 5428, 5439, 5458, 5487, 5509, 5525, 5540]
```

2026-11-27 5,099 → 2026-12-26 5,540（+441）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4edc46db7e92` · [字段定义](../../DATASET.md)*
