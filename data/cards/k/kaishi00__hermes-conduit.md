# kaishi00/hermes-conduit

⭐ 929 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**自托管 Hermes Agent 的 iOS/macOS 原生客户端应用**

原生 SwiftUI 编写的 iPhone、iPad 与 Apple Watch 应用，用于连接用户自托管的 Hermes Agent 仪表盘；登录后同步会话、profiles、bots、工具与定时任务，并与桌面版共享同一数据库。提供流式 Markdown/代码/数学/Mermaid 渲染、工具调用步骤展示、diff 审查卡片、文件与 Artifacts 浏览、Live Pages、项目与聊天分类，以及基于 Gemini Live、Qwen Live、GPT-Live、Grok Live 或本地语音服务器的实时语音通话、CallKit 来电与 CarPlay/Watch 通话。通知、实时语音等扩展功能需在主机上安装配套的 Notifier 插件。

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

- 登录自托管 Hermes 仪表盘，与桌面版共享同一会话数据库
- 支持 Gemini Live/Qwen Live/GPT-Live/Grok Live/本地语音服务器的实时通话与插话
- 渲染工具调用、diff 审查卡片、HTML 预览页与 Live Pages
- Apple Watch 独立通话、CarPlay、Siri 与 CallKit 来电审批

## 适用场景

- 在手机和手表上与自托管 Hermes Agent 对话和审批命令
- 用车载 CarPlay 或 Watch 进行语音通话并听取任务结果
- 在移动端浏览、编辑 Agent 产出的文件与 Live Pages
- 通过语音启动、查询和取消 Hermes 定时任务

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L
> L34: The app works with any Hermes dashboard on its own. The free Hermes Conduit Notifier plugin on your host adds notif

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 661 --> 953
    line [685, 700, 703, 706, 707, 726, 737, 745, 759, 772, 778, 785, 794, 813, 824, 831, 839, 841, 854, 862, 864, 883, 893, 899, 916, 923, 929]
```

2026-11-25 685 → 2026-12-24 929（+244）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `62b9ea71077f` · [字段定义](../../DATASET.md)*
