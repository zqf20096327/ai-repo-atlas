# voygr-tech/placecall

⭐ 127 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**给 AI agent 提供电话外呼能力的 MCP 连接器**

PlaceCall 是一个 MCP 服务器与 agent 技能：agent 提供电话号码或地点描述和英文任务简报，它拨打美英加澳等 25 国商家电话，完成订位、取消/改期、询价、核实信息、穿透 IVR 与等待，返回结果标签、完整转录和录音（所在国允许时），失败呼叫附原因。接入方式覆盖 Claude Code 插件、claude.ai 连接器、ChatGPT 插件目录、Codex 插件及任意 MCP 客户端；浏览器登录即建号送免费额度，或经 API key 调用。部分选项（关录音、改开场提示、列出呼叫记录）仅支持 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拨打电话并处理 IVR、等待与转人工（用户按 1 接管通话）
- 无号码时按地点描述查找候选商家并撰写通话简报
- 每次呼叫返回结果标签、完整转录与录音
- 以 Claude/Codex 插件、claude.ai 连接器与 MCP 服务器多途径接入

## 适用场景

- 让 agent 帮我订餐厅或牙医的预约
- 批量给多家商家询价并逐个回收答复
- 让 agent 核实订单状态或库存信息

## 场景标签

 · 领域:AI agent 工具/语音通信

## 证据(README 行号)

> L5: PlaceCall makes AI phone calls for your agent: it calls businesses in the US, UK, Canada, Australia and 21 more coun
> L74: MCP server (`https://api.voygr.tech/mcp`). You sign in once in a browser; the
> L207: Point the client at `https://api.voygr.tech/mcp` (streamable HTTP transport).

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-28"]
    y-axis "stars" 121 --> 128
    line [122, 123, 122, 123, 124, 125, 126, 127]
```

2026-11-29 122 → 2026-12-28 127（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `bb9ae5040ae9` · [字段定义](../../DATASET.md)*
