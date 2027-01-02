# letta-ai/letta-code

⭐ 4,113 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/letta-ai/letta-code) · [官网](https://www.letta.com) · 组织维护

**带记忆与自我改进的有状态 agent CLI 工具**

Letta Code 是一个有状态 agent harness：agent 具备记忆、身份与跨会话经验，通过重写自身的 memory blocks、skills、system prompt 乃至 harness（mods）实现长期学习。提供 CLI、浏览器（chat.letta.com）与 Telegram/Slack/Discord 消息集成三种交互方式，支持子 agent、hooks、权限模式、cron 调度与多机远程运行。默认接入 Letta Cloud 存储状态，也可本地运行并配置自己的 LLM API key；Windows 原生环境默认禁用自动 dreaming。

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

- agent 通过重写 memory blocks 与 skills 实现自我改进，支持 /sleeptime 定期 dreaming
- MemFS 将全部上下文（含记忆）纳入 git 跟踪，可同步到自定义 GitHub 仓库
- 多入口交互：本地 CLI、浏览器（含移动端）、Telegram/Slack/Discord 等消息集成
- 支持子 agent 调用、crons 调度与跨多台远程计算机运行 agent

## 适用场景

- 在项目目录里运行可长期积累经验的编码/任务 agent
- 通过 Slack/Telegram 与同一个有状态 agent 持续对话
- 让 agent 在多台机器间按 cron 计划自主工作

## 场景标签

`Agent 记忆` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: Letta Code is a stateful agent harness for creating agents that are more like people than tools. Letta Code agents h
> L7: Letta Code can be used interactively, or to power always-on agents that work proactively. Interact with agents throu
> L60: Letta Cloud is the default. On first launch, choose to sign in with Letta or proceed locally; your choice is saved 

## 星数曲线

```mermaid
xychart-beta
    title "letta-ai/letta-code 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3945 --> 4128
    line [3960, 3967, 3969, 3971, 3979, 3991, 4000, 4004, 4008, 4010, 4011, 4016, 4021, 4028, 4036, 4044, 4051, 4056, 4062, 4066, 4072, 4079, 4086, 4099, 4107, 4113, 4113]
```

2026-12-04 3,960 → 2027-01-02 4,113（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `5a9d83f556c9` · [字段定义](../../DATASET.md)*
