# kaishi00/hermes-conduit

⭐ 883 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kaishi00/hermes-conduit) · [官网](https://hermesconduit.app) · 个人维护

**连接自托管 Hermes Agent 的原生 iOS/Apple Watch 客户端**

为运行在自有主机上的 Hermes Agent 提供原生 iPhone、iPad 与 Apple Watch 客户端：登录用户自建的 Hermes dashboard，与桌面端共享同一会话、bot、任务与数据库。聊天支持流式回复、Markdown/Mermaid/数学渲染、工具调用步骤展示、diff 审核卡片、文件附件与文件夹浏览；语音部分提供 Gemini Live、Qwen Live、GPT-Live、Grok Live 及本地语音服务器五种实时通话通道，支持 CallKit 呼入、CarPlay、Siri 与桌面端配套应用。基础功能无需插件，通知与语音通话等需在主机安装免费的 Notifier 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多通道实时语音通话：Gemini Live、Qwen Live、GPT-Live、Grok Live 或自建语音服务器
- 通过 CallKit/Siri/CarPlay 在手机与手表上呼入与拨出 agent
- 聊天内渲染 diff 审核、HTML 页面、Live Pages 与任务看板
- 与桌面端及自建 dashboard 共享同一会话数据库

## 适用场景

- 在外出时用手机或手表与自托管 Hermes Agent 实时语音对话
- 在通勤路上通过 CarPlay 听取 agent 的收件箱报告并逐条处理
- 在手机上审批 agent 提交的代码 diff 或配置变更
- 在手表上接收任务完成通知并批准命令

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: A native iPhone, iPad and Apple Watch app for Hermes Agent. Free, no ads, no tracking.
> L32: Conduit is a touch-first app for your own Hermes agent on iPhone, iPad and Apple Watch, with CarPlay, widgets and L
> L56: - Live voice calls with Gemini Live, Qwen Live, GPT-Live (ChatGPT subscription or API key), Grok Live, or Local Liv

## 星数曲线

```mermaid
xychart-beta
    title "kaishi00/hermes-conduit 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 627 --> 906
    line [650, 655, 659, 666, 685, 700, 703, 706, 707, 726, 737, 745, 759, 772, 778, 785, 794, 813, 824, 831, 839, 841, 854, 862, 864, 883]
```

2026-11-20 650 → 2026-12-19 883（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `b6b4eb6da346` · [字段定义](../../DATASET.md)*
