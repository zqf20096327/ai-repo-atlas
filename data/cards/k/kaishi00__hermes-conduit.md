# kaishi00/hermes-conduit

⭐ 841 · Swift · MIT · 推送 2026-12-14 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**自托管 Hermes Agent 的原生 iOS/Watch 客户端**

面向自托管 Hermes Agent 用户的 SwiftUI 原生客户端，覆盖 iPhone、iPad 与 Apple Watch，并通过 App Store/TestFlight 分发。应用登录用户自己运行的 Hermes dashboard，与桌面端共享同一会话数据库；提供流式 Markdown/代码/数学/Mermaid 渲染、diff 与文件卡片、审批操作、文件浏览、Artifacts 与 Live Pages、任务看板，以及与 Gemini Live/Qwen Live/GPT-Live/Grok Live/本地语音服务器的实时语音通话、CallKit 回呼、CarPlay、Siri 与快捷指令集成。通知与实时语音等部分功能需在主机安装免费 Notifier 插件。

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

- 登录自托管 Hermes dashboard，会话与桌面端共享同一数据库
- 实时语音通话支持 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器
- Apple Watch 独立通话、CallKit 回呼、CarPlay 与 Siri/快捷指令集成
- 聊天内渲染 Mermaid、数学、diff 卡片、HTML 页面与 Live Pages

## 适用场景

- 在手机和手表上随时与自己的 Hermes Agent 对话和审批命令
- 车载场景下通过 CarPlay 用语音查询任务与收件箱
- 多设备间接续同一会话并管理文件与任务看板

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L
> L56: - Live voice calls with Gemini Live, Qwen Live, GPT-Live (ChatGPT subscription or API key), Grok Live, or Local Liv

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 573 --> 863
    line [597, 604, 613, 637, 650, 655, 659, 666, 685, 700, 703, 706, 707, 726, 737, 745, 759, 772, 778, 785, 794, 813, 824, 831, 839]
```

2026-11-15 597 → 2026-12-14 839（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `80a9105add8f` · [字段定义](../../DATASET.md)*
