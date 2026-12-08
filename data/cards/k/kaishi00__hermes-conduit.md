# kaishi00/hermes-conduit

⭐ 785 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**连接自托管 Hermes Agent 的原生 iOS/Watch 客户端**

为自托管 Hermes Agent 提供的原生 iPhone、iPad 与 Apple Watch 应用：登录用户自己运行的 Hermes dashboard，与桌面端共享同一会话、bots、工具与定时任务数据库。聊天侧支持流式 Markdown/代码高亮/数学公式/Mermaid 渲染、工具调用与思考过程展示、文件与 diff 卡片、审批操作；语音侧提供与多家语音服务的实时通话、Watch 与 CarPlay 通话、CallKit 来电。App Store/TestFlight 分发，另有 Mac/Windows/Linux 桌面版；通知与语音等手机端功能需在主机安装免费的 Notifier 插件。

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

- iPhone/iPad/Apple Watch 原生客户端，与桌面端共享同一 dashboard 数据库
- 实时语音通话支持 Gemini Live、Qwen Live、GPT-Live、Grok Live 与本地语音服务器
- diff 审批卡片：逐文件彩色行对比，可 Approve/Change/Skip 并附备注
- 提供 CarPlay、小组件、Live Activities、Spotlight/Siri 集成

## 适用场景

- 在手机和手表上随时与自托管的 Hermes Agent 对话和审批操作
- 通过语音电话启动、查询、取消 Hermes 任务并接听完成来电
- 桌面与手机之间无缝续接同一会话

## 场景标签

`语音 Agent` `聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L
> L34: The app works with any Hermes dashboard on its own. The free Hermes Conduit Notifier plugin on your host adds notif

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 516 --> 809
    line [540, 572, 579, 583, 588, 594, 597, 604, 613, 637, 650, 655, 659, 666, 685, 700, 703, 706, 707, 726, 737, 745, 759, 772, 778, 785, 785]
```

2026-11-08 540 → 2026-12-08 785（+245）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 low · 依据 README sha `96527492102e` · [字段定义](../../DATASET.md)*
