# kaishi00/hermes-conduit

⭐ 945 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**自托管 Hermes Agent 的原生 iOS/Watch 客户端**

Conduit 是面向 Hermes Agent 的原生 SwiftUI 客户端，覆盖 iPhone、iPad 与 Apple Watch，通过登录用户自托管的 Hermes 面板同步会话、bot、工具与定时任务，与桌面版共享同一数据库。聊天支持流式回复、Markdown、Mermaid、diff/review 卡片与文件浏览；语音部分提供 Gemini Live、Qwen Live、GPT-Live、Grok Live 及本地语音服务器的实时通话、CallKit 回呼与唤醒词。基础功能可独立连任意 Hermes 面板，通知、实时语音、Watch 通话等需在主机安装免费的 Notifier 插件。分发渠道为 App Store 与 TestFlight。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iPhone/iPad/Apple Watch/CarPlay 多端原生客户端，与自托管 Hermes 面板共享会话与数据库
- 实时语音通话支持 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器，可打断、锁屏续聊
- 聊天内渲染 diff/review 卡片、HTML 预览页、Live Pages 小应用与 Artifacts 文件管理
- CallKit 来电通知任务结果，支持 Siri、快捷指令与 Action Button 触发

## 适用场景

- 在手机和手表上随时随地与自托管的 Hermes Agent 对话和派活
- 通勤或开车时通过 CarPlay/Watch 用语音查看和审批 Agent 的任务结果
- 在手机上审阅 Agent 产出的代码改动 diff 并逐项批准或修改
- 多设备间同步管理会话、项目文件夹与 Artifacts 文件

## 场景标签

`语音 Agent` `聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L
> L59: - Live voice calls with Gemini Live, Qwen Live, GPT-Live (ChatGPT subscription, API key or Nous credits), Grok Live

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 705 --> 966
    line [726, 737, 745, 759, 772, 778, 785, 794, 813, 824, 831, 839, 841, 854, 862, 864, 883, 893, 899, 916, 923, 929, 934, 935, 939, 945, 945]
```

2026-11-30 726 → 2026-12-29 945（+219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `42b3cd632153` · [字段定义](../../DATASET.md)*
