# YuanYeYouTao/Yuki

⭐ 30 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/YuanYeYouTao/Yuki) · 个人维护 · 中文 README

**自部署的跨平台社交 AI agent：持久身份、长期记忆、可派活**

Yuki 是一个开源（AGPL-3.0）、自行部署的 agent，通过 QQ、Telegram、飞书/Lark 与桌面客户端交互。工作机制上，它可将 Codex、Claude Code、Antigravity 等编码 agent 作为子任务派出（支持 ACP v1 协议），运行在容器化的 Linux 工作区中，具备断点续跑、快照恢复与长期记忆（/ai memory 可查看与撤回）。模型侧支持 Chat Completions、Responses、Claude Messages、Gemini 四种协议。安装走 Docker 或 install.sh 脚本，桌面端为独立发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可调用 Codex、Claude Code、Antigravity 及 ACP v1 兼容 agent 作为子任务
- 容器化 Linux 工作区，重启后任务从断点继续
- 持久身份与长期记忆，支持 /ai memory 纠正与 /ai forgetme 撤回
- 多设备管理：命令运行、文件读写、浏览器与窗口操作

## 适用场景

- 在 QQ/Telegram/飞书群里部署一个有记忆的 AI 成员
- 把编码任务派给多个 agent 并在多台电脑上并行执行
- 需要一个长期在线、可断点续跑的个人 agent 工作台

## 场景标签

`Agent 记忆` `多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L16: Yuki 是一个开源、自己部署的 superagent，工作能力非常强。御三家的 Codex、Claude Code 和 Antigravity，她都能像调用自己的 subagent 一样调用，缓存命中率还一直很高。她也支持 AC
> L108: - **填一个模型 API 就能用全。** 联网搜索、记忆、人物画像、夜间整理、定时任务和子任务装好就有。看图、看视频和听语音跟着模型走：模型会，她就会。少数服务商没有联网搜索接口，那时她只能读网页。
> L95: |在自己电脑上用，最简单|装好 Docker，打开 Yuki Desktop，选「在本机部署 Yuki」，跟着填完就能聊天|

## 星数曲线

```mermaid
xychart-beta
    title "YuanYeYouTao/Yuki 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-22", "2026-12-26"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-27 28 → 2026-12-26 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c2fadfa60db2` · [字段定义](../../DATASET.md)*
