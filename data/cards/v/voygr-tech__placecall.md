# voygr-tech/placecall

⭐ 124 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**让 AI agent 拨打美国商家电话完成预订、询价并返回结果与转录**

PlaceCall 由 Voygr Tech 提供，接受电话号码与英文任务简报后自动拨号、穿过 IVR 与等待，与商家通话，返回带标签的通话结果、完整转录与录音，失败时返回原因（掉线/占线/语音信箱/号码错误）。无号码时可按地点描述查找候选并撰写通话简报。分发形态包括 Claude Code/Codex 插件、claude.ai 连接器、ChatGPT 插件目录条目与通用 MCP server（streamable HTTP），支持浏览器 OAuth 登录或 API key，首次注册赠送免费额度。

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

- 通过 MCP server（api.voygr.tech/mcp）向各类 agent 客户端提供电话呼叫工具
- 每次通话返回标注结果、完整转录与录音，失败附原因
- 支持无号码场景：按地点描述查找商家并生成通话简报
- 提供通话中转接（escalation）通道，按 1 转入人工通话

## 适用场景

- 让 agent 替我拨打餐厅电话订位或改期
- 向多家搬家公司批量获取报价并逐家回收答案
- 帮我确认牙医周四是否有空位
- 没号码时按描述找商家并由 agent 主动致电

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: PlaceCall lets your agent call US businesses to handle reservations, gather
> L60: The Claude Code, Codex and Cursor plugins carry the skill and the PlaceCall
> L194: Point the client at `https://api.voygr.tech/mcp` (streamable HTTP transport).

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 121 --> 125
    line [122, 123, 122, 123, 124, 124]
```

2026-11-22 122 → 2026-12-21 124（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0c26e478a507` · [字段定义](../../DATASET.md)*
