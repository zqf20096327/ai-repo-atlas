# theexperiencecompany/gaia

⭐ 342 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/theexperiencecompany/gaia) · [官网](https://heygaia.io) · 组织维护

**面向个人用户的主动式日常 AI 助理，自动化邮件日历**

开源（PolyForm Noncommercial 许可）的个人 AI 助理：连接 Gmail 后每天自动分拣邮件、起草回复、转成待办；连接日历后在会前给出简报。通过工作流按计划或事件自动运行，自然语言描述即可生成步骤；提供记忆管理、实时语音与本地唤醒词，可经 iMessage、WhatsApp、Telegram、Slack、Discord 及 web/桌面/移动端使用。采用三层 agent 架构，comms agent 只委派任务、后台执行长任务。云托管版开箱即用；自托管需 Linux 服务器或 Mac（约 8 GB 内存）、Node.js 与 Docker，商业用途需企业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接工具即自动运行工作流：邮件分拣、会议简报、提醒无需配置
- 自然语言描述生成工作流，按计划或事件触发并跨工具串联
- 三层 agent 架构：comms agent 仅委派，长任务后台并行执行
- 支持自托管、自带 API key，任意 MCP 服务器即插即用

## 适用场景

- 每天早晨自动分拣 Gmail 收件箱并起草回复
- 会前自动调研与会者与议题生成简报
- 跨多平台（iMessage/WhatsApp/Telegram 等）接收助理提醒
- 在自己的服务器上自托管个人助理

## 场景标签

`AI 助手` `语音 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: GAIA is a personal AI assistant that can automate your whole day. Connect Gmail and it triages your inbox every mor
> L238: GAIA runs three tiers of agents. The one you talk to never does the work itself — it hands off, so the conversatio
> L73: > The licence is **noncommercial**. Personal and non-profit self-hosting is free; running GAIA inside a business ne

## 星数曲线

```mermaid
xychart-beta
    title "theexperiencecompany/gaia 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-12", "2026-12-17", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 330 --> 343
    line [331, 335, 336, 337, 338, 337, 339, 341, 342]
```

2026-11-28 331 → 2026-12-27 342（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e943eb964a52` · [字段定义](../../DATASET.md)*
