# daggerhashimoto/openclaw-nerve

⭐ 873 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**OpenClaw agent 的自托管 Web 驾驶舱：语音、看板与会话控制台**

以 Node.js 前后端实现、部署在 OpenClaw 网关之前的自托管 Web 控制面，提供语音对话（本地 Whisper 转录、多 TTS 提供商）、agent 看板任务委派与审批流、子代理会话树、cron 调度、每 agent 的工作区文件编辑与记忆/身份管理，以及 token 用量、成本与上下文压力的可视化。通过脚本一键安装或 npm 源码构建，默认绑定 127.0.0.1，需运行中的 OpenClaw 网关与 openclaw CLI。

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

- 多 agent 单一控制面：会话树、子代理、cron、看板与审批流
- 语音输入：唤醒词、本地 Whisper 转录、四种 TTS 提供商
- 聊天内渲染图表、diff、数学公式与 Google Maps 嵌入
- token 用量、成本、上下文压力与 Claude Code/Codex 计划限额展示

## 适用场景

- 在一个界面里同时操作和观察多个 OpenClaw agent
- 把任务放上看板让 agent 执行并审批结果
- 长任务运行时跟踪 token 成本与上下文占用
- 用语音与 agent 对话并获得图表等富输出

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **The cockpit OpenClaw deserves.**
> L43: ### Fleet control, not just chat
> L172: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 870 --> 875
    line [872, 871, 872, 871, 872, 871, 873, 874, 873, 873]
```

2026-11-19 872 → 2026-12-18 873（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2e3cf261202d` · [字段定义](../../DATASET.md)*
