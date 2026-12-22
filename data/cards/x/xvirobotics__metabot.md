# xvirobotics/metabot

⭐ 1,023 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/xvirobotics/metabot) · [官网](https://metabot.xvirobotics.com/) · 组织维护 · 中文 README

**自托管个人 AI Agent 工作台，从飞书/Telegram/Slack 等渠道运行多引擎**

在本地机器运行的个人 AI Agent 工作空间与核心控制台：通过统一安装脚本部署 Core Console、IM Bridge、metabot CLI、内置技能与 PM2 服务，将 Codex CLI、Kimi Code、Gemini Antigravity 三种引擎接入飞书/Lark、Telegram、Slack、微信或 Web 聊天。控制台提供聊天、PM 工作区、跨会话记忆库（MetaMemory）、技能中心与 Agent 团队调度；本地 Bearer Token 认证，数据存于 ~/.metabot-core/。要求 Node.js ≥ 22.19 且至少一个引擎的登录凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎接入：Codex CLI（默认）、Kimi Code、Gemini Antigravity 可在同一 bots.json 混合配置
- 五渠道接入：飞书/Lark（WebSocket 长连）、Telegram、Slack Events API、微信（ClawBot）、Web
- Agent Teams 与 Agent Bus：生成专职队友、并行派发任务、SQLite 持久化任务状态
- MetaMemory 跨会话知识库：混合搜索、Markdown 阅读、静态站点托管、可选飞书 Wiki 同步

## 适用场景

- 从飞书群或 Telegram 直接向本地 Codex/Kimi 引擎派发任务并跟进进度
- 在个人机器上集中管理多个 AI Agent 项目、里程碑与记忆文档
- 为不同聊天机器人分配不同引擎并控制群内回复模式

## 场景标签

`聊天机器人` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: _A self-hosted personal AI agent workspace & Core Console (Chat, PM, Memory, Skills, Teams) powered by Codex CLI (GP
> L17:  Core Console · Chat · PM Workspace · MetaMemory · Skill Hub · Agent Teams · Command Palette (Cmd/Ctrl+K)
> L86: - **Agent Teams & Bus** — spawn specialist teammates, dispatch parallel tasks with bounded automatic retries, and t

## 星数曲线

```mermaid
xychart-beta
    title "xvirobotics/metabot 星数(近 13 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1008 --> 1024
    line [1010, 1009, 1010, 1012, 1013, 1015, 1014, 1015, 1013, 1014, 1015, 1018, 1023]
```

2026-11-23 1,010 → 2026-12-22 1,023（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `46ce1dd81452` · [字段定义](../../DATASET.md)*
