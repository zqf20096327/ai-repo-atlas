# daggerhashimoto/openclaw-nerve

⭐ 878 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**OpenClaw agent 的自托管 Web 驾驶舱：语音、看板与会话控制**

面向 OpenClaw 网关的浏览器控制面：多 agent 舰队管理（每 agent 独立工作区、子代理、记忆与技能）、看板任务流、cron 会话可视、工作区文件编辑、语音输入（本地 Whisper 转录）与多 TTS 供应商、内嵌图表/地图/数学渲染、token 用量与成本追踪。架构为浏览器─Nerve(:3080)─OpenClaw 网关(:18789)，前端 React 19 + Vite，后端 Hono on Node.js，MIT 许可，默认绑定 127.0.0.1 并提供密码认证选项。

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

- 单控制面运行多个 agent，每个有独立工作区、子代理、记忆与技能
- 语音功能内建：按住说话、唤醒词、本地 Whisper 转录、四个 TTS 供应商
- 看板工作流、审核循环、提案收件箱与 cron 调度的操作层
- token 用量、成本与上下文压力观测，含 Claude Code 与 Codex 计划额度

## 适用场景

- 集中查看和批准多个 agent 的任务与提案
- 通过语音与 agent 对话并实时查看工作区文件
- 追踪长任务运行中的 token 消耗与成本

## 场景标签

`多智能体` `语音识别` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L48: The moment you care about visibility, control and coordination over your agents, the thread gets too small. You wan
> L58: Run multiple agents from one place. Each agent can have its own workspace, subagents, memory, identity, soul, and s
> L193: OpenClaw remains the engine. Nerve gives it a cockpit.

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 870 --> 879
    line [872, 871, 872, 871, 873, 874, 873, 874, 876, 878, 878]
```

2026-12-02 872 → 2027-01-01 878（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `792f66d56106` · [字段定义](../../DATASET.md)*
