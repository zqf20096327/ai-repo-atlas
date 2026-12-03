# kaishi00/hermes-conduit

⭐ 745 · Swift · MIT · 推送 2026-12-02 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**自托管 Hermes Agent 的原生 iOS/Watch 客户端**

SwiftUI 编写的原生 iPhone、iPad 与 Apple Watch 应用，连接用户自托管的 Hermes Agent 仪表盘，共享其会话、bots、工具与定时任务，并有 Mac/Windows/Linux 桌面版。功能含流式 Markdown/数学/Mermaid 渲染、diff 与富卡片审批、实时语音通话（Gemini Live/Qwen Live/GPT-Live/Grok Live/本地语音服务器）、CarPlay 与小组件、Kanban 任务与群聊、通知内审批工具调用；手机侧的位置、日历、健康等能力默认关闭，经端到端加密仅发往用户自己的主机。通过 App Store 与 TestFlight 分发。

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

- 连接自托管 Hermes 仪表盘，会话与桌面版同一数据库
- 实时语音通话支持 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器
- 通知栏审批工具调用，端到端加密
- Bots 群聊、Kanban 任务板与定时任务管理

## 适用场景

- 在手机和手表上随时与自己的 Hermes agent 对话和派任务
- 通过语音通话远程指挥 agent 并批准其命令
- 多设备间同步会话，与朋友的 bot 同处一个群聊房间

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 402 --> 776
    line [486, 497, 504, 433, 540, 572, 579, 583, 588, 594, 597, 604, 613, 637, 650, 655, 659, 666, 685, 700, 703, 706, 707, 726, 737, 745]
```

2026-10-31 486 → 2026-12-03 745（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `e1967b000afa` · [字段定义](../../DATASET.md)*
