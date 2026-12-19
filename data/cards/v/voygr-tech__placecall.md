# voygr-tech/placecall

⭐ 124 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**让 agent 拨打美国商家电话完成预订、询价并返回结果与转录**

PlaceCall 是一个电话呼叫 API 服务及其客户端集成集合：agent 提供美国电话号码或地点描述与英文任务简报，服务端拨号、穿过 IVR 与等待，返回带标签的呼叫结果、完整转录与录音，失败时返回原因。分发形式包括 Claude Code 插件、skill 文件夹、MCP 服务器（已列入 MCP Registry）、ChatGPT/Codex/OpenAI 插件目录条目以及 claude.ai 连接器。API 需 API key 或浏览器 OAuth 登录，注册即赠免费额度；仅支持美国商家。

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

- 输入电话号码或自然语言地点描述，返回呼叫结果、完整转录与录音
- 提供 Claude Code 插件、skill、MCP 服务器、ChatGPT/Codex 插件等多种接入方式
- 浏览器 OAuth 登录即可创建账户并获得免费呼叫额度
- 支持逐通确认、批量联系多家商家、通话中追加提问

## 适用场景

- 让 agent 代打电话订餐厅或预约
- 批量向多家商家询价并汇总结果
- 核实订单状态或库存信息

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: PlaceCall lets your agent call US businesses to handle reservations, gather
> L23: Give PlaceCall a US number (or a list) and a task in plain English: an
> L185: Point the client at `https://api.voygr.tech/mcp` (streamable HTTP transport).

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 121 --> 125
    line [122, 123, 122, 123, 124, 124]
```

2026-11-20 122 → 2026-12-19 124（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4a9ed7321404` · [字段定义](../../DATASET.md)*
