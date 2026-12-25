# cruzlxyz/livetalk

⭐ 10 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/cruzlxyz/livetalk) · 个人维护

**为 Hermes agent 提供实时全双工语音对话的插件**

Hermes 桌面应用的 composer 迷你条插件，在单个弹窗中提供全双工语音会话：闲聊由语音模型直接作答，需要实时数据、本机操作或工具的请求通过 talk 调用委托给专用 Hermes agent 会话，答案再以语音读回；recall 工具可检索同一会话的历史消息。支持 Gemini Live、ElevenLabs Realtime 与 Grok Voice 三家语音服务商，本地 Python 后端持有上游 WebSocket 与 API key。要求 Hermes >=0.23.0，需配置对应服务商的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种语音服务商可选：Gemini Live、ElevenLabs Realtime、Grok Voice
- talk/recall 工具将语音请求委托给 Hermes agent 会话或检索会话历史
- 全双工与 barge-in：可打断模型播放，服务端覆盖生成中打断
- API key 存于 Hermes 凭据存储，UI 只收到短时会话令牌

## 适用场景

- 与 Hermes agent 进行语音对话并让它代为执行工具操作
- 让语音助手回答关于本会话历史的问题
- 在桌面端用语音查询实时信息（如价格、文件夹内容）

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L13: A composer mini-bar for the Hermes desktop app: a full-duplex voice session in one small popover. Small talk is ans
> L19: ||**Gemini Live** (Google)|**ElevenLabs Realtime**|**Grok Voice** (xAI)|

## 星数曲线

```mermaid
xychart-beta
    title "cruzlxyz/livetalk 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 10, 10]
```

2026-12-03 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `25f1e68fa714` · [字段定义](../../DATASET.md)*
