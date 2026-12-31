# daggerhashimoto/openclaw-nerve

⭐ 878 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**为 OpenClaw 提供实时 Web 控制台的代理操作界面**

Nerve 是运行在 OpenClaw 网关前端的浏览器控制台：提供语音对话（按键说话、唤醒词、本地 Whisper 转写、多个 TTS 提供方）、代理看板任务流、工作区文件浏览与编辑、子代理会话树、内联图表/地图/数学渲染，以及 token 用量与成本可见性。支持本地/混合/云/Tailscale 部署模式，默认绑定 127.0.0.1，需 Node.js 22+、git 与 OpenClaw 网关，macOS/Linux 可用。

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

- 多代理舰队控制平面：每代理独立工作区、子代理、记忆与技能
- 内置语音链路：本地 Whisper 转写、唤醒词、四个 TTS 提供方
- 看板工作流、cron 调度、评审流与提案收件箱
- token 用量、成本、上下文压力与 Claude Code/Codex 计划限额可见

## 适用场景

- 在一个界面中同时操作和观察多个 OpenClaw 代理
- 通过语音与代理对话并让其操作工作区文件
- 用看板给代理分派任务并审批其返回结果
- 跟踪长任务的 token 消耗与成本

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L183: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.
> L186: Browser ─── Nerve (:3080) ─── OpenClaw Gateway (:18789)
> L193: OpenClaw remains the engine. Nerve gives it a cockpit.

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 870 --> 879
    line [872, 871, 872, 871, 873, 874, 873, 874, 876, 878, 878]
```

2026-12-01 872 → 2026-12-31 878（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c26deb4f707c` · [字段定义](../../DATASET.md)*
