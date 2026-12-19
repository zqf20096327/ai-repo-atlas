# crisandrews/ClawCode

⭐ 64 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/crisandrews/ClawCode) · [官网](https://github.com/crisandrews/ClawCode#quick-setup) · 个人维护

**Claude Code 插件：为其添加持久记忆、人格与多渠道消息**

以插件形式运行在 Claude Code 之内（非独立 harness），通过四个生命周期钩子（SessionStart/PreCompact/Stop/SessionEnd）注入 SOUL.md/IDENTITY.md、在上下文压缩前落盘记忆、生成会话摘要；提供双语（西↔英）记忆召回、夜间三阶段 Dreaming 记忆固化、WhatsApp/Telegram/Discord/iMessage/Slack 消息接入、浏览器 WebChat、语音（TTS/STT）与 launchd/systemd 常驻服务。要求 Node.js ≥22，Windows 需在 WSL2 中运行；从 OpenClaw 可经 /agent:import 迁移人格、记忆与技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四钩子生命周期注入人格与记忆，记忆在压缩前落盘
- 夜间 3 阶段 Dreaming 固化，6 加权信号晋升长期记忆
- WhatsApp/Telegram/Discord/iMessage/Slack 多渠道 MCP 接入
- launchd/systemd 服务模式支持 24/7 运行与 webhook 触发

## 适用场景

- 让 Claude Code 跨会话记住我的信息与偏好
- 在 WhatsApp/Telegram 上随时联系我的常驻 agent
- 把 OpenClaw 的 agent 人格和技能迁到 Claude Code 插件里

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L26: ClawCode is a plugin for Claude Code. Install it and Claude Code remembers you between sessions: your name, the age
> L36: ClawCode takes the other route. It extends Claude Code from inside as a plugin, so there's no separate runtime and 

## 星数曲线

```mermaid
xychart-beta
    title "crisandrews/ClawCode 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-11-20 64 → 2026-12-19 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `4cf327baeab0` · [字段定义](../../DATASET.md)*
