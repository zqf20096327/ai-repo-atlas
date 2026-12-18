# kaishi00/hermes-conduit

⭐ 864 · Swift · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**自托管 Hermes Agent 的原生 iOS/iPadOS/Watch 客户端**

Conduit 是面向自托管 Hermes Agent 的原生 SwiftUI 客户端，覆盖 iPhone、iPad、Apple Watch，另有 Mac/Windows/Linux 桌面版本。用户登录自己运行的 Hermes dashboard，跨设备共享会话、机器人、工具与定时任务（同一数据库）。功能包括流式 Markdown/代码/数学/Mermaid 渲染、diff 与富卡片、文件浏览与 Artifacts、Gemini/Qwen/GPT/Grok/本地多路 Live 语音通话、CallKit 来电与 CarPlay。App 通过 App Store 与 TestFlight 分发；通知、实时语音等手机功能需在主机安装免费的 Hermes Conduit Notifier 插件。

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

- 原生 SwiftUI 客户端覆盖 iPhone/iPad/Apple Watch 与桌面端，跨设备同步同一 dashboard 会话
- 支持 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器多种实时语音通道
- 聊天内渲染 Mermaid、diff 卡片、交互式 HTML 页面与 Live Pages
- 支持任务看板、Artifacts 文件浏览、CallKit 来电与 CarPlay

## 适用场景

- 在手机和手表上与自托管的 Hermes Agent 实时语音对话
- 在外出时审批或查看 agent 的文件改动与任务进度
- 在 CarPlay 或锁屏状态下继续与 agent 的通话

## 场景标签

`语音 Agent` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L
> L34: The app works with any Hermes dashboard on its own. The free Hermes Conduit Notifier plugin on your host adds notif

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 615 --> 886
    line [637, 650, 655, 659, 666, 685, 700, 703, 706, 707, 726, 737, 745, 759, 772, 778, 785, 794, 813, 824, 831, 839, 841, 854, 862, 864]
```

2026-11-19 637 → 2026-12-18 864（+227）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `93e2c963fd60` · [字段定义](../../DATASET.md)*
