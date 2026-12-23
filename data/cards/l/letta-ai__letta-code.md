# letta-ai/letta-code

⭐ 4,056 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/letta-ai/letta-code) · [官网](https://www.letta.com/agent) · 组织维护

**有状态记忆型 agent 命令行工具，代理可自我改写记忆成长**

Letta Code 是一个有状态的 agent harness，agent 具备记忆、身份与跨会话的经验积累，通过改写自身记忆块、技能、提示词乃至 mods 实现长期学习。可通过本地 CLI、浏览器（chat.letta.com）或 Telegram/Slack/Discord 等消息渠道交互；支持子代理、多代理调用、hooks、定时任务与跨机器远程计算。默认使用 Letta Cloud，也可切换本地后端并配置自己的 LLM API key。需 Python 3.9+，不支持 Alpine/musl 与 32 位系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 通过 memory blocks 与技能学习自我改写上下文，支持 /sleeptime 周期性 dreaming
- MemFS 将全部上下文纳入 git 追踪，可同步到自定义 GitHub 仓库
- 同一 agent 可从 CLI、浏览器、Slack/Telegram/Discord 等渠道访问
- 支持子代理/多代理调用、hooks、crons 及跨机器远程计算

## 适用场景

- 在项目目录中运行具备长期记忆的编程 agent
- 让同一 agent 在 Slack/Telegram 等消息渠道持续在线服务
- 用 /doctor 与 /palace 调试和查看 agent 的记忆与行为
- 跨多台机器（笔记本/云 VM/Mac Mini）运行同一批 agent

## 场景标签

`Agent 记忆` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Letta Code is a stateful agent harness for creating agents that are more like people than tools. Letta Code agents h
> L7: Letta Code can be used interactively, or to power always-on agents that work proactively. Interact with agents throu
> L60: Letta Cloud is the default. On first launch, choose to sign in with Letta or proceed locally; your choice is saved 

## 星数曲线

```mermaid
xychart-beta
    title "letta-ai/letta-code 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3879 --> 4072
    line [3895, 3901, 3914, 3920, 3923, 3930, 3933, 3942, 3951, 3960, 3967, 3969, 3971, 3979, 3991, 4000, 4004, 4008, 4010, 4011, 4016, 4021, 4028, 4036, 4044, 4051, 4056]
```

2026-11-24 3,895 → 2026-12-23 4,056（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `10311927c1f5` · [字段定义](../../DATASET.md)*
