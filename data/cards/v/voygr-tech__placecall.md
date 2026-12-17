# voygr-tech/placecall

⭐ 123 · Shell · MIT · 推送 2026-12-16 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**给 AI agent 提供拨打美国商家电话能力的服务与 MCP 接入**

PlaceCall 由 Voygr Tech 提供，接受美国电话号码（或地点描述）与英文任务简报，自动拨号、穿过 IVR 与等待，向商家完成预订、询问、报价等事务，返回带标注的通话结果、完整转录与录音，失败通话附原因（挂断/占线/语音信箱/号码错误）。接入方式包括 Claude Code 插件与 skill、claude.ai 连接器、ChatGPT/OpenAI 插件目录、通用 MCP 客户端、Codex 插件与 Hermes Agent；支持浏览器 OAuth 登录或 API key，新账户附免费通话额度。仅覆盖美国号码。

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

- 接受自然语言任务简报，自动拨号并处理 IVR 与等待
- 返回标注结果、完整转录与录音，失败附原因
- 提供 MCP server（streamable HTTP）与多家客户端插件/连接器接入
- 支持无号码场景：按地点描述推荐候选并撰写通话简报

## 适用场景

- 让 agent 代打餐厅/诊所电话完成预订、改期或取消
- 批量向多家商家核实信息或索取报价
- 只有地点描述没有号码时，由服务推荐商家并发起通话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: PlaceCall lets your agent call US businesses to handle reservations, gather
> L52: MCP server (`https://api.voygr.tech/mcp`). You sign in once in a browser; the
> L185: Point the client at `https://api.voygr.tech/mcp` (streamable HTTP transport).

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-30", "2026-12-13", "2026-12-17"]
    y-axis "stars" 118 --> 124
    line [119, 121, 122, 123, 122, 123]
```

2026-11-18 119 → 2026-12-17 123（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9a6a4c276f94` · [字段定义](../../DATASET.md)*
