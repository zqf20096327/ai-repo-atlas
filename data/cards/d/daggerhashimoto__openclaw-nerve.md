# daggerhashimoto/openclaw-nerve

⭐ 876 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**OpenClaw 的浏览器控制台：语音、看板、会话与用量统一管理**

面向 OpenClaw 用户的实时 Web 控制台，位于 OpenClaw Gateway 之前，提供多 agent 车队管理、会话树、看板任务委派、工作区文件浏览与编辑、cron 调度、语音输入（本地 Whisper 转写）与多 TTS、图表/地图/数学等富媒体渲染，以及 token 用量与成本观测。前端 React 19 + Vite，后端 Hono on Node.js。需要 Node.js 22+、git 与 openclaw CLI 及一个 OpenClaw 网关，支持本地/混合/云/Tailscale 部署，默认绑定 127.0.0.1 并提供密码认证。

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

- 多 agent 控制平面：每 agent 独立工作区、记忆、身份与技能
- 语音：push-to-talk、唤醒词、本地 Whisper 转写、多 TTS 提供商
- 看板任务流与提案审批、cron 运行以独立会话呈现
- token 用量、成本与上下文压力观测，含 Claude Code 与 Codex 计划限额

## 适用场景

- 在一处查看、审批和分发多个 agent 的任务
- 通过语音与 agent 对话并实时查看其工作区文件
- 追踪长任务运行中的 token 消耗与成本

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L173: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.
> L183: OpenClaw remains the engine. Nerve gives it a cockpit.
> L176: Browser ─── Nerve (:3080) ─── OpenClaw Gateway (:18789)

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 870 --> 877
    line [872, 871, 872, 871, 873, 874, 873, 874, 876, 876]
```

2026-11-26 872 → 2026-12-25 876（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `804d3aa46416` · [字段定义](../../DATASET.md)*
