# Tencent-RTC/agent-skills

⭐ 18 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Tencent-RTC/agent-skills) · [官网](https://trtc.io) · 组织维护 · 中文 README

**面向开发者的 TRTC/IM SDK 接入助手技能包**

以 agent skill 形式分发的 TRTC 接入助手：通过 npx 安装到 Claude Code、Cursor、CodeBuddy、Codex 等 IDE，用自然语言描述需求后路由到对应接入路径，逐步指导实现会议、通话、聊天、离线推送等能力，并支持 SDK 日志分析、文档查询与错误码检索。通过 .trtc-session.yaml 保存进度以便跨会话续作。部分产品（Live、RTC Engine）的引导接入尚未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言路由到接入路径，逐步指导实现并验证
- 支持 TRTC/IM/TUI/崩溃日志的离线分析（/sdk-log 触发）
- 接入进度本地存档于 .trtc-session.yaml，可跨会话续作
- 覆盖 Web/iOS/Android/HarmonyOS NEXT/Flutter 多平台

## 适用场景

- 在我的 React 应用中接入视频会议
- 为现有 Android 应用添加音视频通话
- 用自然语言排查集成报错并分析 SDK 日志
- 搭建语音 AI 客服或实时翻译应用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Describe what you want to build in plain language. The skill routes your request to the right integration path, asks
> L46: Supported TRTC capabilities and scenarios include **video conferencing**, **audio and video calling**, **instant me

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-RTC/agent-skills 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2027-01-02"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-03 16 → 2027-01-02 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `63e34d705b91` · [字段定义](../../DATASET.md)*
