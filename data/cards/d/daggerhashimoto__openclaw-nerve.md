# daggerhashimoto/openclaw-nerve

⭐ 872 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**OpenClaw 的实时 Web 控制台：语音对话与 agent 任务管理**

为 OpenClaw gateway 提供浏览器端操作界面的自托管控制台：以单控制面运行多个 agent，每个 agent 拥有独立工作区、子 agent、记忆与技能；提供流式聊天、本地 Whisper 语音转录与多 TTS、看板任务委派与审批流、cron 调度的会话化展示、文件浏览器与代码编辑器，以及 token 用量与成本跟踪。安装脚本处理依赖、克隆与构建，要求 Node.js 22+ 与 openclaw CLI，默认绑定 127.0.0.1 并提供可选密码认证。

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

- 单控制面管理多个 agent 及其子 agent、工作区与记忆
- Push-to-talk 与唤醒词语音输入，本地 Whisper 转录，四个 TTS 提供方
- 看板工作流、提案收件箱、review 流与 cron 会话化运行
- token 用量、成本、上下文压力与 Claude Code/Codex 计划限额跟踪

## 适用场景

- 在浏览器里统一查看和操作多个 agent 的状态与任务
- 把任务委派到看板并审批 agent 返回的结果
- 长任务运行时跟踪 token 花费与上下文占用
- 通过语音与 agent 对话并实时编辑其工作区文件

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L39: Run multiple agents from one place. Each agent can have its own workspace, subagents, memory, identity, soul, and s
> L161: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.
> L164: Browser ─── Nerve (:3080) ─── OpenClaw Gateway (:18789)

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-10", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-26", "2026-12-01"]
    y-axis "stars" 870 --> 877
    line [873, 874, 875, 876, 873, 874, 873, 872, 871, 872, 872]
```

2026-10-29 873 → 2026-12-01 872（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7e91079d653d` · [字段定义](../../DATASET.md)*
