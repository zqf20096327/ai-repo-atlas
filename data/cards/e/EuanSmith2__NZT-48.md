# EuanSmith2/NZT-48

⭐ 11 · Python · NOASSERTION · 推送 2026-07-22 · [GitHub](https://github.com/EuanSmith2/NZT-48) · 个人维护

**自托管个人 AI 系统：Telegram 交互、Obsidian 库作记忆**

自托管在个人电脑上的 AI 助手系统，通过 Telegram 作为唯一交互界面，将记忆存于用户自己的 Obsidian markdown 库。七个分工 agent（简报、研究、商务、任务、学习、通话准备、记忆）处理日常事务，所有外发动作需用户批准。采用两级路由：琐碎请求走本地 3B 模型，推理请求走 Claude Code headless；语音转录用 faster-whisper 本地完成。安装依赖 Claude Code 订阅，Linux/WSL 支持尚在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个分工 agent 覆盖简报、研究、商务、任务、学习等场景
- 两级路由：本地 3B 模型处理琐碎请求，Claude Code 处理推理
- 外发动作需经批准门（approval gate），入站内容过 prompt-injection 清洗器
- 记忆以 HOT-CACHE.md 为核心的 Obsidian markdown 库承载

## 适用场景

- 每天 07:30 在 Telegram 收到任务/日程/天气简报
- 用商务 agent 起草冷接触邮件、跟踪销售管线
- 把现有 Obsidian/Notion/Bear 笔记接入为可检索上下文
- 通过语音便签向助手提交任务并本地转录

## 场景标签

`AI 助手` `知识库管理` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L13: NZT-48 is a self-hosted personal AI system that runs on your own machine, keeps its memory in your Obsidian vault, 
> L28: - ⚡ **Two-tier routing** — trivial exchanges hit a local 3B model in under a second; anything that reasons goes to 
> L139: Claude Code headless runs every agent call — `ANTHROPIC_API_KEY` is stripped from the child environment, so there 

## 星数曲线

```mermaid
xychart-beta
    title "EuanSmith2/NZT-48 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2026-12-31 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b059e1cebea0` · [字段定义](../../DATASET.md)*
