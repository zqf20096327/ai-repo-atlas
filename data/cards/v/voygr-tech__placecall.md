# voygr-tech/placecall

⭐ 128 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**让 AI agent 拨打电话的 MCP 连接器与服务**

PlaceCall 是面向 AI agent 的电话呼叫服务：用户提供电话号码或地点描述加英文任务，服务拨号、穿越 IVR 与等待接听，完成预订、询价、信息核实等，返回结果标签、完整转录与录音（所在国允许时）。以 MCP 服务器与 Claude Code/Codex/Cursor 插件、claude.ai/ChatGPT 连接器形式分发，支持浏览器登录或 API key 两种鉴权。首次注册赠送免费额度；关闭录音等部分选项需 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拨打美英加澳等 30 国商家电话，返回结果、转录与录音
- 无号码时可按地点描述自动查找候选并撰写通话简报
- 通话中可转接给用户：按 1 直接与商家通话
- 提供 MCP 服务器、Claude Code 插件、ChatGPT 插件与多种客户端接入

## 适用场景

- 让 agent 帮我订餐厅、预约牙医或取消预约
- 同时联系多家商家逐个询价并汇总结果
- 让 AI 替我穿过电话菜单和等待音找到真人

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: PlaceCall MCP connector
> L5: PlaceCall makes AI phone calls for your agent: it calls businesses in the US, UK, Canada, Australia and 26 more coun
> L207: Point the client at `https://api.voygr.tech/mcp` (streamable HTTP transport).

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 121 --> 129
    line [123, 122, 123, 124, 125, 126, 127, 128, 128]
```

2026-12-02 123 → 2027-01-01 128（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0e75c1cef971` · [字段定义](../../DATASET.md)*
