# daggerhashimoto/openclaw-nerve

⭐ 874 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**给 OpenClaw 用户的多 agent 实时网页控制台**

面向 OpenClaw gateway 的自托管 Web 控制面：浏览器中提供流式对话、语音（本地 Whisper 转写、唤醒词、四种 TTS）、多 agent 编队管理（每个 agent 有独立工作区/子代理/记忆）、kanban 任务板、cron 会话视图、工作区文件编辑、内联图表与 token 用量/成本可见性。需 OpenClaw gateway 与 Node.js 22+，提供一键安装脚本或手动 git clone + npm 构建，默认绑定 127.0.0.1，暴露网络需开启密码认证。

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

- 多 agent 单一控制面：工作区、子代理、会话树、身份与技能检查
- 语音内置：Push-to-talk、唤醒词、本地 Whisper 转写、四种 TTS 提供商
- kanban 工作流、review 流程、proposal 收件箱与 cron 调度
- 用量可观测：token、成本、上下文压力与 plan limits

## 适用场景

- 在浏览器里同时操作多个 OpenClaw agent 而不翻聊天记录
- 把任务派到看板上让 agent 执行并审批结果
- 语音与 agent 对话并查看内联图表/地图输出
- 跟踪长任务的 token 花费与上下文压力

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L34: The moment you care about visibility, control and coordination over your agents, the thread gets too small. You wan
> L173: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.
> L183: OpenClaw remains the engine. Nerve gives it a cockpit.

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-22"]
    y-axis "stars" 870 --> 875
    line [871, 872, 871, 872, 871, 873, 874, 873, 874, 874]
```

2026-11-23 871 → 2026-12-22 874（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cda1a606afad` · [字段定义](../../DATASET.md)*
