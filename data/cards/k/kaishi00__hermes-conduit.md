# kaishi00/hermes-conduit

⭐ 923 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**自托管 Hermes Agent 的原生 iOS/iPadOS/Watch 客户端**

一个原生 SwiftUI 编写的 iPhone、iPad 与 Apple Watch 应用，用于连接用户自托管的 Hermes Agent 面板：登录后同步桌面端的会话、bot、工具与定时任务。聊天部分支持流式回复、Markdown/数学公式/Mermaid、图片视频附件、文件与文件夹浏览；语音部分提供基于 Gemini Live、Qwen Live、GPT-Live、Grok Live 或本地语音服务器的实时通话、CallKit 来电、CarPlay 与 Siri 集成。免费分发于 App Store 与 TestFlight，桌面端另有 Mac/Windows/Linux 版本。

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

- 与自托管 Hermes 面板共用同一会话数据库，跨设备接续对话
- 支持 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器的实时语音通话
- Apple Watch 独立通话、命令审批、CarPlay 与 Siri/快捷指令集成
- 工具调用、委派 agent 进度、diff 审核卡与 Live Pages 展示

## 适用场景

- 在手机上随时与自己的 Hermes agent 聊天和派任务
- 开车时通过 CarPlay 语音查询收件箱报告
- 在手表上审批 agent 发起的命令
- 手机、平板、桌面间同步同一套会话与项目文件

## 场景标签

`聊天机器人` `语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 641 --> 948
    line [666, 685, 700, 703, 706, 707, 726, 737, 745, 759, 772, 778, 785, 794, 813, 824, 831, 839, 841, 854, 862, 864, 883, 893, 899, 916, 923]
```

2026-11-24 666 → 2026-12-23 923（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 low · 依据 README sha `5cd4424ace0d` · [字段定义](../../DATASET.md)*
