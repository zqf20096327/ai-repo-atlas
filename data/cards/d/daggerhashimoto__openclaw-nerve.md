# daggerhashimoto/openclaw-nerve

⭐ 873 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**为 OpenClaw 用户提供语音对话与 agent 看板的 Web 控制台**

Nerve 是部署在 OpenClaw gateway 前端的浏览器控制面板，提供多 agent 管理、语音对话（本地 Whisper 转写与多 TTS 提供商）、kanban 任务板、子 agent 会话、工作区文件编辑、内联图表与用量/成本观测。架构上通过 WebSocket/SSE/REST 代理 OpenClaw gateway 的能力，OpenClaw 本体仍是引擎。安装器自动处理依赖与构建，要求 Node.js 22+、git 与 openclaw CLI，默认绑定 127.0.0.1，暴露网络前需开启密码认证。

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

- 多 agent 控制面：每 agent 独立工作区、记忆与技能
- 语音输入支持本地 Whisper 转写、唤醒词与四种 TTS 提供商
- kanban 任务板、cron 调度、审查流程与提案收件箱
- token 用量、成本与上下文压力观测，支持 Claude Code/Codex 计划限额

## 适用场景

- 在浏览器里集中操控和审查多个 OpenClaw agent
- 通过看板下发任务并审批 agent 提交的结果
- 用语音与 agent 对话并跟踪长任务的 token 开销

## 场景标签

`多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L171: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.
> L181: OpenClaw remains the engine. Nerve gives it a cockpit.
> L53: Crons, session trees, kanban workflows, review loops, proposal inboxes, and model overrides. Nerve gives agent work

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16"]
    y-axis "stars" 870 --> 875
    line [873, 872, 871, 872, 871, 872, 871, 873, 874, 873, 873]
```

2026-11-17 873 → 2026-12-16 873（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8b8e8ded2584` · [字段定义](../../DATASET.md)*
