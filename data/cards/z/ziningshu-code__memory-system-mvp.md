# ziningshu-code/memory-system-mvp

⭐ 693 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ziningshu-code/memory-system-mvp) · [官网](https://github.com/ziningshu-code/memory-system-mvp#install) · 个人维护 · 中文 README

**为 Node.js 聊天应用提供跨会话对话记忆检索的 SDK**

面向 Node.js 聊天后端的长时记忆 SDK：当早期消息超出模型上下文窗口时，用当前问题检索同一用户的历史对话，将相关片段按原文放入发给聊天模型的请求中。SDK 包装应用现有的 OpenAI-compatible Chat Completions 调用，并把每轮完整对话存入应用的 SQLite 数据库；嵌入模型可本地运行或用服务商 API，聊天与嵌入可使用不同服务商。要求 Node.js 22 或 24，检索核心复用 LongMemory（Apache-2.0），项目代码为 MIT。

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

- 包装现有 chat.completions 调用即可接入，返回结构保持不变，支持流式
- 按 userId/sessionId（可加 personaId）隔离记忆，重启后可复用
- 对话文本与索引存于本地 SQLite（data/memory.sqlite）
- 聊天与嵌入服务可配置为不同提供商，支持自定义嵌入维度

## 适用场景

- 给我的 Node.js 聊天应用加上跨会话的长期记忆
- 模型上下文装不下历史消息时检索相关对话片段
- 让不同角色（persona）各自维护独立记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Memory System V2 is a long-term memory SDK for Node.js chat apps. When earlier messages have dropped out of the mode
> L5: The SDK wraps your app’s existing OpenAI-compatible Chat Completions call and saves each completed exchange in your 

## 星数曲线

```mermaid
xychart-beta
    title "ziningshu-code/memory-system-mvp 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 720
    line [77, 100, 123, 151, 185, 231, 232, 236, 249, 268, 265, 286, 322, 343, 355, 374, 398, 421, 446, 467, 500, 523, 543, 596, 631, 662, 662]
```

2026-12-04 77 → 2027-01-02 662（+585）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e27985b06f0b` · [字段定义](../../DATASET.md)*
