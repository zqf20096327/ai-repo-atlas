# leon-ai/leon

⭐ 17,764 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/leon-ai/leon) · [官网](https://getleon.ai) · 个人维护 · 中文 README

**开源个人 AI 助手：本地运行，记住用户并代为执行日常任务**

由 Louis Grenard 自 2017 年起开发的个人 AI 助手，通过 agent 循环、隔离 worker 中的工具执行、渐进式上下文管理和分层记忆（临时上下文、持久偏好、每日摘要、按 profile 隔离）来完成用户日常任务。支持本地与远程模型，可在用户自己的机器上运行。当前处于 2.0 alpha 开发阶段（develop 分支），桌面应用未发布，可本地运行未完成的新 web app；旧版文档描述的是 pre-agentic 版本。Node.js >= 24，git clone 源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 5.8 天,年发版 3,23 位贡献者
- 涨星:近 1 天 **+4**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:—

## 能力要点

- 自有 agent 循环：根据工具结果决策、检查结果并从失败恢复
- 渐进式上下文管理与多层记忆，按 profile 隔离
- 工具在隔离 worker 中声明与执行，独立调用可并发
- Aurora 组件库在对话中呈现图表、表单与可视化回答

## 适用场景

- 在本地运行一个了解自己偏好与日常的 AI 助手
- 通过对话连接 Spotify 等自有工具并让助手执行任务
- 让助手生成图表、代码等交互式回答

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Your open-source personal AI assistant.
> L93: A good model matters. So does everything around it. Leon has its own continuous agent loop, tool execution in isola
> L128: - **Personal AI should belong to you.** An assistant that knows you well will hold things that matter to you. That

## 星数曲线

```mermaid
xychart-beta
    title "leon-ai/leon 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 17638 --> 17774
    line [17649, 17656, 17666, 17668, 17671, 17676, 17684, 17686, 17691, 17692, 17702, 17704, 17711, 17719, 17727, 17731, 17730, 17734, 17741, 17748, 17753, 17762, 17763, 17763]
```

2026-11-08 17,649 → 2026-12-08 17,763（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e5d7c35addaf` · [字段定义](../../DATASET.md)*
