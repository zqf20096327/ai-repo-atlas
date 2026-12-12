# kaishi00/hermes-conduit

⭐ 831 · Swift · MIT · 推送 2026-12-12 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**连接自托管 Hermes Agent 的 iOS/Watch 原生客户端**

为自托管 Hermes Agent 提供的 iPhone、iPad、Apple Watch 原生 SwiftUI 客户端，通过登录用户自己运行的 Hermes dashboard 同步会话、bot、工具与定时任务，与桌面端共享同一数据库。聊天支持流式回复、Markdown/数学/Mermaid 渲染、文件与图片附件、diff 审核卡片、Artifacts 浏览；语音部分提供 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器的实时通话、CallKit 来电与 Watch 通话。通知、实时语音等手机功能需在主机安装免费的 Notifier 插件。通过 App Store 与 TestFlight 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iPhone/iPad/Apple Watch 原生客户端，与桌面端共享同一会话数据库
- 实时语音通话支持 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器
- 支持 CallKit 来电、CarPlay、Siri、快捷指令与 Live Activities
- 聊天内渲染 diff 卡片、HTML 预览页与 Live Pages 小应用

## 适用场景

- 在手机和手表上与自己的自托管 Hermes Agent 对话
- 通勤或锁屏状态下用语音继续处理 agent 任务
- 在手机上审核 agent 提交的文件改动并批准或驳回

## 场景标签

`语音 Agent` `聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 565 --> 847
    line [588, 594, 597, 604, 613, 637, 650, 655, 659, 666, 685, 700, 703, 706, 707, 726, 737, 745, 759, 772, 778, 785, 794, 813, 824]
```

2026-11-13 588 → 2026-12-12 824（+236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `6438111cafd3` · [字段定义](../../DATASET.md)*
