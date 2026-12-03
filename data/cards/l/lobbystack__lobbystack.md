# lobbystack/lobbystack

⭐ 75 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/lobbystack/lobbystack) · [官网](https://lobbystack.com) · 组织维护

**自托管的 AI 电话/聊天前台：接听、预约、留言、转接**

MIT 许可的 TypeScript 单体仓库，为商家接听来电与网站聊天、预约、留言并转接人工。含合作伙伴控制台（白标转售、Stripe Connect 计费）、电话号码管理（Twilio/Telnyx）与日历同步（Google Calendar/Cal.com/Calendly）。语音依赖 OpenAI GPT-Live 且暂不支持其他语音模型，智能体可用任意 OpenAI 兼容端点；仅处理呼入电话，不同步 CRM。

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

- 一个 agent 核心同时服务电话与聊天渠道，工具跨渠道生效
- 白标合作伙伴控制台，通过自有 Stripe 账户向客户计费
- REST API、CLI 与 MCP 服务器，支持 Zapier 连接
- Docker Compose/Railway/自有服务器自托管

## 适用场景

- 为诊所等商家自动接听来电并完成预约
- 代理商以自有品牌转售 AI 前台服务给多个客户商家
- 在浏览器测试通话中验证 agent 配置

## 场景标签

`语音 Agent` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: ### The open-source AI receptionist you can self-host, white-label and resell
> L7: LobbyStack answers phone calls and website chats for businesses, books appointments, takes messages and transfers ca
> L55: OpenAI GPT-Live answers inbound calls in 15 languages, on Twilio or Telnyx numbers. It transfers callers to the bus

## 星数曲线

```mermaid
xychart-beta
    title "lobbystack/lobbystack 星数(近 25 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 36 --> 78
    line [44, 45, 46, 39, 47, 49, 51, 52, 54, 55, 56, 57, 59, 60, 61, 63, 64, 65, 67, 68, 69, 70, 71, 74, 75]
```

2026-10-31 44 → 2026-12-03 75（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `73472449f5ce` · [字段定义](../../DATASET.md)*
