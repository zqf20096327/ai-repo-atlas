# kaishi00/hermes-conduit

⭐ 929 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**自托管 Hermes Agent 的原生 iOS/Apple Watch 客户端**

Conduit 是连接用户自托管 Hermes Agent 仪表盘的原生 SwiftUI 应用，覆盖 iPhone、iPad 与 Apple Watch，提供流式聊天（Markdown、代码高亮、数学公式、Mermaid、富卡片、diff 审核卡片）、语音通话（Gemini/Qwen/GPT/Grok/本地 Live）、任务看板、Artifacts 文件浏览、Live Pages 与跨设备会话同步等。基础功能独立于插件可用；在主机上安装免费 Notifier 插件后解锁通知、实时语音、Watch 通话与项目等手机端功能。通过 App Store 与 TestFlight 分发，另有 Mac/Windows/Linux 桌面版。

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

- 原生 SwiftUI 客户端，连接自托管 Hermes 仪表盘，会话与桌面版同一数据库
- 流式回复支持 Markdown、数学公式、Mermaid、HTML 预览与 diff 审核卡片
- 语音通话接入 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器
- 支持 CarPlay、Apple Watch、Siri、小组件与 Live Activities

## 适用场景

- 在手机和手表上与自己部署的 Hermes Agent 对话和审批命令
- 通过语音通话启动、查询和取消 Agent 任务
- 在移动端浏览、编辑 Hermes 主机上的项目文件与 Artifacts

## 场景标签

`聊天机器人` · 领域:对话与助手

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `1daf95dd3bf6` · [字段定义](../../DATASET.md)*
