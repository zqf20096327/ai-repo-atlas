# voygr-tech/placecall

⭐ 126 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**给 AI agent 提供拨打美国商家电话的服务：预约、询价、转录**

PlaceCall 通过 API、MCP 服务器与 agent 技能/插件，让 Claude Code、Codex、ChatGPT 等 agent 拨打美国商家电话，处理预约、取消、改期、核实信息、询价与批量联系；无号码时按描述查找候选商家并生成通话 brief。每次通话返回带标签的结果、完整转录与录音，失败通话返回原因（挂断、占线、语音信箱、错号）。支持通话中转接给用户（按 1 接管），前几次通话免费，账户通过浏览器登录创建。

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

- 提供 REST API、MCP 服务器与多种 agent 插件/技能接入方式
- 通话返回带标签结果、完整转录与录音
- 支持无号码时按自然语言描述查找商家并生成 brief
- 通话中可将电话转接给用户接管

## 适用场景

- 让 agent 代打餐厅预约或牙医问诊电话
- 批量向多个商家询价并逐条回收答复
- 没有电话号码时让服务查找商家并发起联系

## 场景标签

`语音 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: PlaceCall makes AI phone calls for your agent: it calls US businesses to handle
> L60: The Claude Code, Codex and Cursor plugins carry the skill and the PlaceCall
> L194: Point the client at `https://api.voygr.tech/mcp` (streamable HTTP transport).

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 121 --> 127
    line [122, 123, 122, 123, 124, 125, 126]
```

2026-11-27 122 → 2026-12-26 126（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e351c5654b01` · [字段定义](../../DATASET.md)*
