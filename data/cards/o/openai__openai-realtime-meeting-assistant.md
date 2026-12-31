# openai/openai-realtime-meeting-assistant

⭐ 282 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/openai/openai-realtime-meeting-assistant) · 组织维护

**语音操控 Kanban 看板的 Realtime API 会议助手示例**

OpenAI 官方提供的 Go 语言示例应用，演示如何用 Realtime API 实现站会语音助手：服务器用 Pion WebRTC 混合多人房间音频，发送给 Realtime 对端，通过 function calling 触发看板更新（建票、移动、加标签、改备注、删票）。依赖 Go 1.26+ 与 Opus 库，经 git clone 源码运行；无内置认证与访问控制，无 API key 时房间可用但助手不更新卡片。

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

- 多人 WebRTC 房间音频混合后送 Realtime 模型处理
- function calling 驱动看板的增删改与标签操作
- 会话过期后自动重连并同步当前看板状态
- 可通过环境变量更换 Realtime 模型与指令/工具配置

## 适用场景

- 站会上用语音直接更新共享 Kanban 看板
- 学习 Realtime API 与 function calling 的集成方式
- 多设备多人同时加入同一语音会议房间

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L8: This demo showcases how to use the OpenAI Realtime API to interact through voice with a Kanban board during a standu
> L10: It is implemented as a Go application using Pion WebRTC, Gorilla WebSocket, Opus audio encoding/decoding, and the R
> L66: The assistant uses GPT-Realtime-2.1 to process the mixed audio directly and call board tools. It does not request a

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-realtime-meeting-assistant 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-10", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 276 --> 283
    line [277, 278, 279, 280, 281, 282]
```

2026-12-01 277 → 2026-12-31 282（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `84cb50ed1c42` · [字段定义](../../DATASET.md)*
