# lf1up/careersim

⭐ 27 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/lf1up/careersim) · [官网](https://careersim.ai) · 个人维护

**B2C 网页应用：用 AI 人设模拟练习职业谈判与面试对话**

CareerSIM 是面向个人的 B2C Web 应用，让用户在模拟器中练习行为面试、艰难对话等职业场景，并获得数据化反馈。架构为 web（Next.js）+ api（Fastify/PostgreSQL）+ agent（Python/LangGraph 生成式对话引擎，内嵌 Chroma 检索）三服务，加共享基础设施；语音模式经自托管 LiveKit SFU 与 agent-voice worker（faster-whisper/Piper）走 STT→LangGraph→TTS。支持 Free/Plus/Pro 订阅与插件扩展；四个旧服务已标记弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LangGraph 驱动的多 AI 人设对话练习引擎，支持文字与语音双通道
- 语音模式：LiveKit WebRTC SFU + faster-whisper STT + Piper TTS
- 插件机制可扩展 API 路由、页面与模拟提供方
- 三档订阅（Free/Plus/Pro），计费支持 Creem 与 Polar

## 适用场景

- 练习行为面试与困难职场对话
- 录制语音模式进行口语演练
- 自托管部署一套职业模拟练习平台

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: CareerSIM is a direct-to-consumer (B2C) web application that helps individuals master critical career skills through
> L11: The platform empowers users to build confidence and competence for career-defining moments. By leveraging a LangGra

## 星数曲线

```mermaid
xychart-beta
    title "lf1up/careersim 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-20", "2026-12-22"]
    y-axis "stars" 26 --> 29
    line [27, 28, 27, 27]
```

2026-11-23 27 → 2026-12-22 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e94c19c43608` · [字段定义](../../DATASET.md)*
