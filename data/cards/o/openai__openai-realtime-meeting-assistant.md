# openai/openai-realtime-meeting-assistant

⭐ 280 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-realtime-meeting-assistant) · 组织维护

**OpenAI Realtime API 语音看板助手示例应用**

官方 Go 示例：用 OpenAI Realtime API + WebRTC 构建会议助手，多人进入同一 WebRTC 房间，服务端用 Pion 混合参会者音频发给 Realtime 对端，通过 function calling 触发看板卡片增删、移动、加标签等更新。需 Go 1.26+ 与 Opus 库（pkg-config），需设置 OPENAI_API_KEY；无鉴权与访问控制，同一 URL 任何人可加入房间；跨网会议需自行配置 STUN/TURN。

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

- Realtime API 语音驱动看板：建卡/移动/加标签/改备注/删卡
- Pion WebRTC 多人同房间，服务端混音后送 Realtime 对端
- function calling 触发看板更新，工具与指令可在 kanban.go 定制
- 会话过期自动重连助手，无需重启会议

## 适用场景

- 站会中用语音直接更新共享看板
- 学习 Realtime API + WebRTC + function calling 的集成方式
- 基于示例定制自己的语音操作应用

## 场景标签

`语音 Agent` `工作流自动化` `教程课程` · 领域:效率与自动化

## 证据(README 行号)

> L8: This demo showcases how to use the OpenAI Realtime API to interact through voice with a Kanban board during a standu
> L10: It is implemented as a Go application using Pion WebRTC, Gorilla WebSocket, Opus audio encoding/decoding, and the R
> L111: The assistant is configured as a voice-operated Kanban board operator. It can:

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-realtime-meeting-assistant 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-10", "2026-12-24"]
    y-axis "stars" 276 --> 281
    line [277, 278, 279, 280]
```

2026-11-25 277 → 2026-12-24 280（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `270ce2f3651b` · [字段定义](../../DATASET.md)*
