# daggerhashimoto/openclaw-nerve

⭐ 874 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**OpenClaw 的实时 Web 驾驶舱：语音、看板、会话与用量管理**

面向 OpenClaw 用户的浏览器端控制面，部署于 gateway 之前，通过 WS/SSE/REST 代理连接网关。提供多 agent 车队管理（每个 agent 有独立 workspace、子 agent、memory 与 skills）、待办 Desk、kanban 任务板、cron 调度、子 agent 会话树、实时富输出（图表、diff、地图、数学公式）、token 用量与成本面板、语音交互（本地 Whisper 转录、多 TTS provider）。前端 React 19/Vite，后端 Hono/Node.js。需 Node.js 22+ 与 openclaw CLI，支持本地/混合/云/Tailscale 部署，默认绑定 127.0.0.1 并提供密码认证。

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

- 多 agent 车队控制面：workspace、memory、identity、skills 逐 agent 管理
- 语音交互：push-to-talk、wake word、本地 Whisper 转录、多 TTS provider
- kanban 任务板与 review 流、proposal inbox、cron 调度作为 agent 运行操作面
- 用量可见性：token 用量、成本、上下文压力与 Claude Code/Codex plan limits

## 适用场景

- 从一处运行和监控多个 OpenClaw agent
- 把任务委托到看板上并审批 agent 返回结果
- 长任务执行中跟踪 token 用量与上下文压力
- 通过语音与 agent 对话并实时编辑其 workspace

## 场景标签

`多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L42: Run multiple agents from one place. Each agent can have its own workspace, subagents, memory, identity, soul, and s
> L169: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 870 --> 875
    line [874, 873, 872, 871, 872, 871, 872, 871, 873, 874, 874]
```

2026-11-14 874 → 2026-12-13 874（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5117414cbc3a` · [字段定义](../../DATASET.md)*
