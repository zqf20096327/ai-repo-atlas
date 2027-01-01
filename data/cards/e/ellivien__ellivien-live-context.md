# ellivien/ellivien-live-context

⭐ 4 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ellivien/ellivien-live-context) · 个人维护

**为 AI 伴侣提供可编辑的会话线程上下文笔记的 JS 模块**

一个为 AI 伴侣应用设计的按线程上下文模块：每个对话维护三条短字段（Mood/Events/Needs），由小型辅助模型（Apprentice）读取最多 24 条近期消息自动更新，主伴侣模型只接收这些短字段；用户也可在无模型情况下手动编辑。默认更新调度为首次对话后检查、每 30 条消息检查、重开旧线程时检查，笔记 8 小时过期。含浏览器面板示例、provider 中立的 JavaScript 实现与离线指南，无依赖、无 API key、可离线运行。存储、认证与模型连接由使用者自行提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每线程三条短字段（Mood/Events/Needs）的上下文摘要机制
- 可手动编辑笔记，自动更新需接入自选的本地或托管辅助模型
- 浏览器面板示例使用本地存储，无 API 凭据
- 无依赖、无 API key，demo 与测试可完全离线运行

## 适用场景

- 长对话中让伴侣模型记住早期请求而不被最近消息窗口挤掉
- 话题结束后手动修正笔记内容
- 在自建伴侣聊天应用中作为参考实现集成上下文管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L26: Each conversation owns its own note. A small helper model (the **Apprentice**) reads recent messages and updates th
> L34: You can edit a note without any model. For automatic updates, connect your preferred local or hosted helper. You ch
> L44: This is a reference implementation for an existing chat app. You provide storage, authentication and the connection

## 星数曲线

```mermaid
xychart-beta
    title "ellivien/ellivien-live-context 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `646055e3231e` · [字段定义](../../DATASET.md)*
