# amicrew/amicrew

⭐ 6 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/amicrew/amicrew) · 组织维护 · 中文 README

**自托管的多 Bot AI Agent 平台，可接飞书等 IM**

以 Bot 为核心的自托管 AI Agent 平台：每个 Bot 拥有独立工作目录、身份与记忆，Bot 间可互相派活并开分身并发任务。内置消息塑形压缩上下文、长期/近期两区记忆、定时任务与待办确认机制，git clone 模式下主 Bot 具备自更新能力。支持接入飞书/钉钉/Telegram/Discord/Slack 等 IM，默认无遥测、无内置沙箱，需 Node.js 22.19+，以 npm/npx 或源码方式运行，基于 pi 底座构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 Bot 管理：Bot 间派活、分身并发、结果回投会话
- 消息塑形压缩已结束回合，降低 token 消耗
- 自动检测本机 pi/Claude Code 等工具的 API key 并一键导入
- 接入飞书/钉钉/Telegram/Discord/Slack/Mattermost

## 适用场景

- 在个人电脑上自托管多个各有分工的 AI Bot
- 通过飞书/钉钉等 IM 远程调用自己的 Bot
- 让多个 Bot 互相协作完成并发任务

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L9: AmiCrew —— 以 Bot 为核心的 AI Agent 平台。易用、好用、高性价比。
> L117: 本地配过 API key 的话，最快 **1 分钟开聊**：首次打开模型页（**配置 › 模型**，尚未接入模型时）会自动检测本机 **pi、Claude Code、Codex CLI、CodeBuddy CLI、Qwen Co
> L136: AmiCrew 以 pi（`@earendil-works/pi-coding-agent`）为底座：提示词装配、工具协议、Agent Skills、会话管理都来自它。

## 星数曲线

```mermaid
xychart-beta
    title "amicrew/amicrew 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-31 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2127099e531e` · [字段定义](../../DATASET.md)*
