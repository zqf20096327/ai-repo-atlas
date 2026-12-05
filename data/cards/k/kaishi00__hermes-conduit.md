# kaishi00/hermes-conduit

⭐ 772 · Swift · MIT · 推送 2026-12-04 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**为自托管 Hermes Agent 提供的原生 iOS/Apple Watch 客户端**

Conduit 是连接用户自托管 Hermes Agent 面板的 SwiftUI 原生客户端，覆盖 iPhone、iPad 与 Apple Watch，另有 Mac/Windows/Linux 桌面版可单独或配对使用。它登录用户自己运行的 Hermes 面板，与桌面端共享同一数据库，同步会话、机器人、定时任务与 Artifacts。功能包括流式对话（Markdown/数学/Mermaid）、多引擎实时语音通话、Watch 命令审批、CarPlay、群聊机器人、任务看板与可选的手机数据接入（位置/日历/健康等），端到端加密直达用户主机。主机端安装免费的 Notifier 插件可解锁通知、实时语音等手机特性。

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

- iPhone/iPad/Apple Watch 原生客户端，登录自托管 Hermes 面板，与桌面端共享同一数据库
- 实时语音通话支持 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器
- Watch 端命令审批、CallKit 回拨、CarPlay、Siri 与 Shortcuts 集成
- 可选手机数据接入（位置/日历/健康/快捷指令），端到端加密直达自托管主机

## 适用场景

- 在手机和手表上随时与自己的 Hermes Agent 对话并审批命令
- 通勤时通过 CarPlay 或 Watch 与 Agent 语音交互、查询任务结果
- 在多设备间同步会话、机器人和定时任务的管理
- 让 Agent 读取日历、位置等手机数据来执行日程类任务

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L
> L55: - Live voice calls with Gemini Live, Qwen Live, GPT-Live (ChatGPT subscription or API key), Grok Live, or Local Liv

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 400 --> 805
    line [504, 433, 540, 572, 579, 583, 588, 594, 597, 604, 613, 637, 650, 655, 659, 666, 685, 700, 703, 706, 707, 726, 737, 745, 759, 772]
```

2026-11-02 504 → 2026-12-05 772（+268）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 low · 依据 README sha `a9c3a5646163` · [字段定义](../../DATASET.md)*
