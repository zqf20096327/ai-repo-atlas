# voygr-tech/placecall

⭐ 126 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**给 agent 用的 AI 电话服务：拨打商家处理预订与询价**

PlaceCall 是面向 AI agent 的电话外呼服务：给定电话号码和英文任务简报（询问、报价、预订），拨打电话、穿透 IVR 与等待，返回结果、完整转录和录音（依国家法规）。也支持无号码时按描述查找商家。通过 REST API、Claude Code/Codex/Cursor 插件、MCP 服务器（已在官方 MCP Registry）及 claude.ai/ChatGPT 连接器接入，浏览器登录即建账户并含免费额度；关闭录音等少数选项需 API key。仅限拨打美英加澳等 25 个国家的电话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言 brief 驱动外呼，返回结果、转录与录音
- 支持预订、取消、询价、查库存及批量联系多家商家
- 以 MCP 服务器与插件接入 Claude Code、Codex、Cursor 等
- 商家需要真人时来电转接给用户（call 升级通道）

## 适用场景

- 让 agent 代打餐厅、牙医等预订与确认电话
- 向多家搬家公司批量获取报价
- 没号码时让 agent 按描述找商家并打电话

## 场景标签

 · 领域:AI agent 语音工具/电话自动化

## 证据(README 行号)

> L3: PlaceCall makes AI phone calls for your agent: it calls businesses in the US, UK, Canada, Australia and 21 more coun
> L61: MCP server (`https://api.voygr.tech/mcp`). You sign in once in a browser; the
> L194: Point the client at `https://api.voygr.tech/mcp` (streamable HTTP transport).

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 121 --> 127
    line [122, 123, 122, 123, 124, 125, 126, 126]
```

2026-11-28 122 → 2026-12-27 126（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6bd1ec75ebd2` · [字段定义](../../DATASET.md)*
