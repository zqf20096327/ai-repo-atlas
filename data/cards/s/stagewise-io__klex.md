# stagewise-io/klex

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/stagewise-io/klex) · [官网](https://klex.bot) · 组织维护

**可自托管的自主机器人团队，擅长记忆与自我改进**

Klex 提供隔离、可观察的自主 bot：以 MCP 为核心构建 agent 循环，通过 MCP 服务器接收消息、唤醒 bot 并发起实时音视频通话（当前支持 LiveKit）。bot 拥有单一持久会话保证跨渠道上下文一致，每次任务后会反思并整理为技能（skills）。运行时只访问独立的隔离 data-directory，不触碰宿主机的其他内容。可通过连接 Klex Cloud 获得应用集成与推送通知，数据与推理 API key 仍由本地 bot 持有。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP-native 架构：消息、唤醒、实时通话均经 MCP 扩展实现
- 单一持久默认会话，跨渠道共享上下文
- 任务后反思并自动整理为技能，实现自我改进
- 支持本地自托管，数据与 API key 归本地 bot 所有

## 适用场景

- 在 Slack 等渠道部署可被 @唤起的自主数字同事
- 通过语音通话与 bot 实时对话
- 自托管并自行配置模型、推理提供商与 MCP 服务器

## 场景标签

`Agent 框架` `AI 助手` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Isolated, observable, autonomous bots that **excel at memory and self-improvement**. Tools, machines and coding envi
> L56: ### Klex bots are *mcp-native*

## 星数曲线

```mermaid
xychart-beta
    title "stagewise-io/klex 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-05", "2026-12-07"]
    y-axis "stars" 8 --> 48
    line [11, 28, 29, 30, 31, 33, 34, 38, 41, 43, 44, 45, 45]
```

2026-11-02 11 → 2026-12-07 45（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `79c7710eeb9d` · [字段定义](../../DATASET.md)*
