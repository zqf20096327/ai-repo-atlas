# kaishi00/hermes-conduit

⭐ 939 · Swift · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**自托管 Hermes Agent 的原生 iOS/iPadOS/Watch 客户端**

Conduit 是面向 Hermes Agent 的原生 SwiftUI 客户端，覆盖 iPhone、iPad、Apple Watch，另有 Mac/Windows/Linux 桌面版。用户连接自己运行的 Hermes dashboard，会话、profile、bot、定时任务与桌面端共享同一数据库。功能包括流式 Markdown/数学/Mermaid 聊天渲染、工具调用与 diff 审批卡片、文件浏览与 Artifacts 管理、Live Pages 小应用，以及基于 Gemini Live、Qwen Live、Grok Live、GPT-Live 或本地语音服务器的实时语音通话。通知与语音等增强功能需在主机安装免费的 Notifier 插件。通过 App Store 与 TestFlight 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多端共享同一 dashboard 数据库，会话跨设备接续
- Gemini Live/Qwen Live/Grok Live/GPT-Live/本地语音服务器的实时语音通话
- 工具调用审批、diff 审阅卡片与 Live Pages 交互渲染
- CarPlay、Apple Watch 独立通话、Siri 与快捷指令入口

## 适用场景

- 在手机和手表上远程操控自己的 Hermes Agent
- 与 agent 语音通话并审批它提交的命令
- 在车上或锁屏时通过语音查询收件报告
- 在 iOS 上浏览和编辑 agent 工作目录中的文件

## 场景标签

`聊天机器人` `AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L
> L59: - Live voice calls with Gemini Live, Qwen Live, GPT-Live (ChatGPT subscription, API key or Nous credits), Grok Live

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 683 --> 962
    line [706, 707, 726, 737, 745, 759, 772, 778, 785, 794, 813, 824, 831, 839, 841, 854, 862, 864, 883, 893, 899, 916, 923, 929, 934, 935, 939]
```

2026-11-28 706 → 2026-12-27 939（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `521327f615b8` · [字段定义](../../DATASET.md)*
