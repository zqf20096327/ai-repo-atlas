# daggerhashimoto/openclaw-nerve

⭐ 874 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**为 OpenClaw 提供浏览器端控制台：语音、看板、会话与用量管理**

面向 OpenClaw 用户的 Web 控制台，部署于网关之前（默认端口 3080），将多个 agent 的操作集中到一个界面：Desk 待办视图、会话树与子 agent、kanban 任务板与审批流、cron 调度、工作区文件浏览与编辑、本地 Whisper 语音转录与多 TTS、图表/diff/地图等富输出渲染，以及 token 用量与成本跟踪。支持本地/混合/云/Tailscale 四种部署模式，默认绑定 127.0.0.1，可开启密码认证。依赖 Node.js 22+、git 与 OpenClaw 网关。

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

- 多 agent 集群控制面：工作区、记忆、身份、技能按 agent 隔离
- 本地 Whisper 转录与四个 TTS 提供商的语音交互
- kanban 任务板、子 agent 会话树与审批/提案收件箱
- token 用量、成本与上下文压力跟踪

## 适用场景

- 在一个界面管理并监督多个 OpenClaw agent 的运行
- 通过看板把任务派发给 agent 并审批产出
- 用语音与 agent 对话并查看富媒体回复
- 跟踪长任务的 token 花费与上下文压力

## 场景标签

 · 领域:LLM 基础设施/agent 运维界面

## 证据(README 行号)

> L167: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.
> L177: OpenClaw remains the engine. Nerve gives it a cockpit.

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 10 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 870 --> 875
    line [874, 873, 872, 871, 872, 871, 872, 871, 873, 874]
```

2026-11-13 874 → 2026-12-12 874（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8f3a79537ca8` · [字段定义](../../DATASET.md)*
