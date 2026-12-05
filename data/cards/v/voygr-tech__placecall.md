# voygr-tech/placecall

⭐ 123 · Shell · MIT · 推送 2026-12-04 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**让 agent 拨打美国商家电话完成订位、咨询、询价的通话 API 与插件**

PlaceCall 提供 API 与 MCP 服务器：给 agent 一个美国电话号码和一段英文任务简报（brief），服务代拨电话、穿过 IVR 与等待、与商家对话，返回标注的呼叫结果、完整转录与录音，失败时附原因（挂断/占线/语音信箱/空号）。没有号码时可根据地点描述搜索候选商家并生成简报。接入方式覆盖 Claude Code 插件与 skill、claude.ai 连接器、ChatGPT/Codex 插件目录、通用 MCP 客户端与 Hermes Agent；前 250 通电话免费，账户通过浏览器登录创建。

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

- 以 REST API 与 MCP 服务器（io.github.voygr-tech/placecall）两种形式提供
- 返回标注结果、完整转录与录音，失败呼叫附带原因
- 支持 Claude Code/Codex/Cursor 插件、claude.ai 与 ChatGPT 连接器
- 无号码时按自然语言描述查找候选商家并撰写通话简报

## 适用场景

- 让 Claude Code 帮我给餐厅打订位电话并拿到转录
- 给一批商家发询价任务并收回结构化结果
- 只有地点描述时让 agent 找到商家并致电确认

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: PlaceCall lets your agent call US businesses to handle reservations, gather
> L52: MCP server (`https://api.voygr.tech/mcp`). You sign in once in a browser; the
> L186: Point the client at `https://api.voygr.tech/mcp` (streamable HTTP transport).

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-30", "2026-12-05"]
    y-axis "stars" 104 --> 124
    line [110, 105, 112, 114, 115, 117, 118, 119, 121, 122, 123, 123]
```

2026-11-02 110 → 2026-12-05 123（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e2aad3e6836c` · [字段定义](../../DATASET.md)*
