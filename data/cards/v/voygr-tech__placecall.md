# voygr-tech/placecall

⭐ 126 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**让 AI agent 拨打美国商家电话完成预订、咨询、报价的服务**

PlaceCall 提供电话呼叫 API 与技能插件：给定美国号码（或地点描述）与英文任务简报，机器人拨打、穿越 IVR 与等待，向商家完成预订、改期、核验信息或询价，返回带标签的通话结果、完整转录与录音。接入方式覆盖 Claude Code 插件、claude.ai 连接器、ChatGPT 插件目录、Codex、通用 MCP 客户端及原始 REST API。注册即送免费额度；安装旧版本（<6.6.0）会因 API 字段变更而无法报告结果，需升级。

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

- 拨打美国商家电话，返回结果标签、完整转录与录音
- 无号码时按地点描述查找候选商家并生成通话简报
- 支持 Claude Code/Codex/Cursor 插件、MCP 服务器与 REST API 多种接入
- 通话中可转接给用户接管（按 1 直接通话）

## 适用场景

- 让 agent 帮我打电话订餐厅或牙医预约
- 批量联系多家商家询价并汇总逐项答复
- 没电话号码时让 agent 找到商家并代为致电

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: PlaceCall makes AI phone calls for your agent: it calls US businesses to handle
> L60: The Claude Code, Codex and Cursor plugins carry the skill and the PlaceCall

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d30aef601204` · [字段定义](../../DATASET.md)*
