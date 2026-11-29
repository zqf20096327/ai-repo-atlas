# DreamDonghao/insoulforge

⭐ 58 · C++ · AGPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/DreamDonghao/insoulforge) · 个人维护 · 中文 README

**面向 QQ 群聊的 Agent 架构聊天机器人后端**

基于 C++23 与 Drogon 的 OneBot 协议聊天机器人后端，不含聊天平台协议实现，需配合 NapCat 或 SnowLuma 等 OneBot 实现使用。采用 Router/Jev/Executor 多模型分工：Jev 结构化决策模型或 Router LLM 判断是否回复，Executor 生成回复并调用工具。提供 Web 管理后台管理会话、模型、提示词与工具；支持 Lua 自定义工具、HTTP MCP 工具接入、人物记忆与好感度评分、可选 Embedding 长期记忆召回。统一以 Docker Compose 部署。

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

- Jev 结构化决策与 Router LLM 兜底的回复决策机制
- 人物记忆提取、好感度评分与可选 Embedding 语义召回
- Lua 脚本自定义工具与 HTTP MCP 服务接入
- Web 管理后台统一管理模型、提示词与工具配置

## 适用场景

- 为 QQ 群搭建可自定义人设的智能回复机器人
- 通过 Lua 脚本或 MCP 为机器人扩展天气、搜索等工具
- 管理跨会话消息共享与长期人物记忆

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: 一个基于 Agent 架构的智能 QQ 群聊机器人后端。
> L14: - **Jev 决策与智能回复** - 可选用 Jev 专用结构化决策模型快速判断是否回复，减少高频判断对聊天模型的依赖；低置信度或请求失败时由 Router LLM 兜底，再由 Executor 生成回复与调用工具

## 星数曲线

```mermaid
xychart-beta
    title "DreamDonghao/insoulforge 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-26", "2026-11-29"]
    y-axis "stars" 50 --> 59
    line [53, 54, 56, 51, 56, 57, 58, 58]
```

2026-10-27 53 → 2026-11-29 58（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9dd2e1d42b63` · [字段定义](../../DATASET.md)*
