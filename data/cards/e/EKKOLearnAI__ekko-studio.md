# EKKOLearnAI/ekko-studio

⭐ 12,132 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/EKKOLearnAI/ekko-studio) · [官网](https://ekkostudio.xyz) · 组织维护 · 中文 README

**本地优先的多 Agent 聊天、编码与可视化工作流工作台**

Ekko Studio 是一个本地优先的 AI 工作台，可在自有机器上运行 Ekko Agent、Hermes Agent 及 Claude Code、Codex 等编码类 Agent，提供单聊、群聊、可视化工作流、定时任务、看板、文件浏览器、用量统计等功能。支持 Windows/macOS/Linux 桌面端、Web 自托管（npm 或 Docker），并配 iOS/Android 伴侣应用实现跨设备跟进。编码类 Agent 的 CLI 需安装在后端所在机器；群聊支持 @mention 路由与上下文压缩，会话数据以本地 SQLite 持久化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接 14 种编码 Agent，支持流式响应、工具调用轨迹与生成文件预览
- Vue Flow 可视化工作流，含条件分支、循环与审批门
- 统一配置 Telegram/Discord/Slack/飞书/钉钉/QQBot/微信等 10 个平台通道
- 多 Profile 管理，按 Profile 隔离配置、会话、任务与用量

## 适用场景

- 在一台机器上集中管理多个编码 Agent 并跟踪其任务
- 把多个 Agent 拉进群聊分工协作或编排成可视化流程
- 通过 Telegram/微信等平台渠道远程触发 Agent 对话
- 从手机端实时查看桌面/自托管 Studio 的任务进度

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Run Ekko Agent, Hermes Agent, Claude Code, and Codex on your own machine.
> L43: |Multi-agent runtime|Connects the agents listed below with streaming responses, tool traces, generated-file preview
> L54: Single chat, group chat, and workflows share the same Agent catalog. Coding agents run on the machine hosting the S

## 星数曲线

```mermaid
xychart-beta
    title "EKKOLearnAI/ekko-studio 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11788 --> 12163
    line [11819, 11828, 11833, 11834, 11844, 11846, 11851, 11855, 11858, 11864, 11869, 11916, 11950, 11961, 11977, 11991, 12006, 12012, 12027, 12031, 12039, 12045, 12065, 12066, 12110, 12132]
```

2026-11-26 11,819 → 2026-12-25 12,132（+313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c2caaff3c91e` · [字段定义](../../DATASET.md)*
