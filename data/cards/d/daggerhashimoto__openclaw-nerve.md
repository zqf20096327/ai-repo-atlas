# daggerhashimoto/openclaw-nerve

⭐ 872 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**OpenClaw 的自托管实时 Web 控制台：语音、看板与会话管理**

以浏览器界面运行于 OpenClaw 网关之前的控制层：将多个 agent 的会话树、子 agent、看板任务、cron 定时、工作区文件编辑、记忆与配置管理集中到一处；支持语音输入（本地 Whisper 转写、多 TTS 提供方）、聊天内图表/地图/数学公式渲染，以及 token 用量、成本与上下文压力的观测。默认绑定 127.0.0.1，暴露网络需开启密码认证；需 Node.js 22+ 与 OpenClaw 网关，支持 macOS 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 控制平面：工作区、子 agent、记忆、身份与技能逐一切换管理
- 语音输入（push-to-talk、唤醒词、本地 Whisper 转写）与四种 TTS 提供方
- 看板任务流、cron 会话化运行、提案收件箱与审批流
- token 用量、成本、上下文压力与计划限额的可视化

## 适用场景

- 在浏览器里统一操作和监视我运行的多个 OpenClaw agent
- 用语音和 agent 对话，并把任务派到看板上审批
- 通过手机远程查看 agent 的任务进度和开销

## 场景标签

`多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L32: The moment you care about visibility, control and coordination over your agents, the thread gets too small. You wan
> L39: Run multiple agents from one place. Each agent can have its own workspace, subagents, memory, identity, soul, and s
> L163: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 10 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-10", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-26", "2026-12-02"]
    y-axis "stars" 870 --> 877
    line [874, 875, 876, 873, 874, 873, 872, 871, 872, 872]
```

2026-10-30 874 → 2026-12-02 872（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `49c0f8ed5be3` · [字段定义](../../DATASET.md)*
