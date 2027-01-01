# lobbystack/lobbystack

⭐ 98 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lobbystack/lobbystack) · [官网](https://lobbystack.com) · 组织维护

**给企业/代理商自托管的电话与聊天 AI 前台，含预约与白标转售**

TypeScript 单体仓库（PostgreSQL + Redis）构建的开源 AI 前台：通过 Twilio/Telnyx 号码接听 15 种语言的来电，同一 agent 核心同时处理网站聊天与 Instagram DM，提供预约（同步 Google Calendar/Cal.com/Calendly）、留言、转接人工与知识库问答。面向想自建前台服务的开发者与代理商，提供白标伙伴控制台、Stripe Connect 计费、REST API、CLI 与 MCP server。限制：仅接听来电、不与 CRM 同步、语音仅支持 OpenAI GPT-Live。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 agent 核心驱动电话、网站聊天与 Instagram DM 多渠道
- 白标伙伴控制台：多商户、自有域名与 Stripe Connect 计费
- REST API + CLI + MCP server 三种程序化接入方式
- Docker 一键脚本部署，MIT 许可可 fork 转售

## 适用场景

- 为诊所等商户自托管电话预约前台
- 代理商白标转售 AI 前台服务并按自有品牌计费
- 把 Claude/ChatGPT 等 MCP 客户端接入商户数据做管理操作

## 场景标签

`语音 Agent` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: ### The open-source AI receptionist you can self-host, white-label and resell
> L7: LobbyStack answers phone calls and website chats for businesses, books appointments, takes messages and transfers ca
> L55: OpenAI GPT-Live answers inbound calls in 15 languages, on Twilio or Telnyx numbers. It transfers callers to the bus

## 星数曲线

```mermaid
xychart-beta
    title "lobbystack/lobbystack 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 73 --> 100
    line [75, 76, 77, 79, 82, 86, 88, 89, 90, 91, 92, 93, 94, 97, 98, 98]
```

2026-12-03 75 → 2027-01-01 98（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c94a2ec88853` · [字段定义](../../DATASET.md)*
