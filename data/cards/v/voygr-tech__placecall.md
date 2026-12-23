# voygr-tech/placecall

⭐ 125 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**给 AI agent 提供拨打美国商家电话能力的 API 服务**

PlaceCall 是一项代 AI agent 拨打电话的服务：输入美国电话号码（或地点描述）和英文任务简报，它负责拨号、穿过 IVR 菜单与等待保持，完成订位、询价、核实信息等任务，返回标注结果、完整转录与录音，失败时返回原因（挂断/忙线/语音信箱/空号）。接入方式包括 Claude Code/Codex/Cursor 插件、MCP 服务器、claude.ai 连接器和 ChatGPT 插件目录；通过浏览器 OAuth 登录或 API key 鉴权，新账户附赠免费额度，由前 Google Maps/Search 开发者创建。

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

- 输入号码或地点描述+自然语言 brief，返回通话结果、转录与录音
- 提供 Claude Code 插件、MCP 服务器（已入官方 MCP Registry）、ChatGPT/Codex 插件目录等多渠道接入
- 支持批量联系多个商家并逐项返回答复，支持中途把通话转接给用户
- 浏览器登录即建号送免费额度，无需复制 key

## 适用场景

- 让 Claude Code/Codex 等 agent 帮我打电话订餐厅、牙医预约
- 一次性联系多个商家询价比价
- 没有商家电话时，按地点描述让它查找并致电

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: PlaceCall makes AI phone calls for your agent: it calls US businesses to handle
> L55: Every call returns a labeled outcome, the full transcript and the recording.
> L61: MCP server (`https://api.voygr.tech/mcp`). You sign in once in a browser; the

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 121 --> 126
    line [122, 123, 122, 123, 124, 125, 125]
```

2026-11-24 122 → 2026-12-23 125（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `62206836b4e9` · [字段定义](../../DATASET.md)*
