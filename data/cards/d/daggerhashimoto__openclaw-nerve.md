# daggerhashimoto/openclaw-nerve

⭐ 872 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**OpenClaw 的实时 Web 驾驶舱：语音、看板与多 Agent 控制**

Nerve 是部署在 OpenClaw 网关之前的浏览器端控制面，提供多 Agent 管理（每 Agent 独立工作区、记忆与技能）、推到谈话/唤醒词语音输入、本地 Whisper 转写、多种 TTS、看板任务委派、cron 会话化运行、文件浏览与在线编辑、token 用量与成本观测。默认绑定 127.0.0.1，需 Node.js 22+ 与 OpenClaw 网关，支持本地/混合/云/Tailscale 四种部署模式，以 install.sh 一键脚本或 git clone 手动安装。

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

- 多 Agent 舰队控制：统一控制面切换工作区、会话树与子 Agent
- 语音内置：推到谈话、唤醒词、本地 Whisper 转写、四种 TTS
- 看板工作流与提案收件箱，Agent 建议任务待人工审批
- 用量可观测：按 provider 统计花费、计划限额与上下文压力

## 适用场景

- 从手机或浏览器集中操控多个 OpenClaw Agent
- 用看板给 Agent 派活并审批其提交的结果
- 通过语音与 Agent 对话并追踪 token 成本

## 场景标签

`多智能体` `LLM 可观测性` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L164: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.
> L174: OpenClaw remains the engine. Nerve gives it a cockpit.

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 870 --> 875
    line [873, 874, 873, 872, 871, 872, 871, 872, 872]
```

2026-11-07 873 → 2026-12-07 872（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ba6b526c6df9` · [字段定义](../../DATASET.md)*
