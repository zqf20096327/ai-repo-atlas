# kaishi00/hermes-conduit

⭐ 813 · Swift · MIT · 推送 2026-12-10 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**为自托管 Hermes Agent 提供原生 iOS/macOS 客户端**

Conduit 是 Hermes Agent 的原生 SwiftUI 客户端，覆盖 iPhone、iPad、Apple Watch 与桌面端（Mac/Windows/Linux）。它连接用户自托管的 Hermes dashboard，与桌面端共享同一会话数据库，提供流式 Markdown 回复、Mermaid 图、文件与 diff 卡片、多设备同步、Artifacts 与文件夹浏览。语音部分支持 Gemini Live、Qwen Live、GPT-Live、Grok Live 及本地语音服务器，并有 Watch 端呼叫、CarPlay、Siri 集成。App 通过 App Store 与 TestFlight 分发，无需自建时依赖主机上的 Notifier 插件解锁通知与语音功能。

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

- 与自托管 Hermes dashboard 共享会话、bots、工具与定时任务，多端同一数据库
- 实时语音通话支持 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器
- Apple Watch 独立通话、CarPlay、Siri、Live Activities 与桌面端同款聊天
- 内置 Notifier 插件后解锁通知、实时语音、富卡片与手机端功能

## 适用场景

- 在手机和手表上随时与自己的 Hermes agent 对话和语音通话
- 在通勤路上审批 agent 提交的代码变更 diff
- 在手机上接续桌面端开始的会话，浏览 agent 生成的文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L
> L34: The app works with any Hermes dashboard on its own. The free Hermes Conduit Notifier plugin on your host adds notif

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 26 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 556 --> 836
    line [579, 583, 588, 594, 597, 604, 613, 637, 650, 655, 659, 666, 685, 700, 703, 706, 707, 726, 737, 745, 759, 772, 778, 785, 794, 813]
```

2026-11-11 579 → 2026-12-10 813（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `d6c3d24b79ac` · [字段定义](../../DATASET.md)*
