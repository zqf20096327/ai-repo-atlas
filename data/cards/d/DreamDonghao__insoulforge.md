# DreamDonghao/insoulforge

⭐ 58 · C++ · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/DreamDonghao/insoulforge) · 个人维护 · 中文 README

**给 QQ 群聊部署基于 Agent 架构的智能回复机器人后端**

基于 C++23 与 Drogon 的 OneBot 协议聊天机器人后端，不含聊天平台协议实现，需配合 NapCat 或 SnowLuma 等 OneBot 实现使用。核心为 Router/Executor 分工的 Agent 流程：Jev 或 Router LLM 判定是否回复，Executor 生成回复并调用工具。提供 Web 管理后台管理会话、模型预设、提示词与工具；支持群友记忆提取与好感度评分（可关）、可选 Embedding 长期记忆召回、语音与图片识别、图片生成、Lua 自定义工具、HTTP MCP 工具接入及跨会话消息共享。统一以 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Jev 结构化决策模型优先判定回复，低置信度时 Router LLM 兜底
- 群友记忆自动提取与好感度评分，可选 Embedding 语义召回长期记忆
- Lua 脚本自定义工具与 HTTP MCP 服务接入，支持 Web 后台配置
- 语音转写、图片识别与 generate_image 图片生成/编辑

## 适用场景

- 为 QQ 群部署可定制人设的自动回复机器人
- 通过 Lua 脚本或 MCP 给机器人扩展查询类工具
- 让机器人维护群友档案、长期记忆与好感度

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: 一个基于 Agent 架构的智能 QQ 群聊机器人后端。
> L14: - **Jev 决策与智能回复** - 可选用 Jev 专用结构化决策模型快速判断是否回复，减少高频判断对聊天模型的依赖；低置信度或请求失败时由 Router LLM 兜底，再由 Executor 生成回复与调用工具
> L117: **Jev 路由**：Jev 是 TypeSafe 的 System One 结构化决策模型，

## 星数曲线

```mermaid
xychart-beta
    title "DreamDonghao/insoulforge 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-18"]
    y-axis "stars" 56 --> 59
    line [57, 58, 58]
```

2026-11-19 57 → 2026-12-18 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `18c6a17a2250` · [字段定义](../../DATASET.md)*
