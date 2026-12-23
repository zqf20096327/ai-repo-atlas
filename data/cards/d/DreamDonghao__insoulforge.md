# DreamDonghao/insoulforge

⭐ 60 · C++ · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/DreamDonghao/insoulforge) · 个人维护 · 中文 README

**给 QQ 群主/开发者：基于 Agent 架构的智能群聊机器人后端**

基于 C++23 与 Agent 架构的 QQ 群聊机器人后端，遵循 OneBot 协议标准，本身不含聊天平台协议实现，需配合 NapCat/SnowLuma 等 OneBot 实现使用。核心机制为 Jev 结构化决策模型与 Router LLM 分层判定是否回复，Executor 负责生成回复并调用工具；支持长期记忆提取、好感度评分、可选 Embedding 语义召回、Lua 自定义工具、HTTP MCP 服务接入及 Vue3 Web 管理后台。统一使用 Docker Compose 部署。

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

- Jev 决策模型快速判定回复，低置信度由 Router LLM 兜底
- 自动提取群友喜好与重要事件，可选 Embedding 语义召回长期记忆
- Lua 脚本与异步 HTTP 自定义工具，支持接入 HTTP MCP 服务
- Web 管理后台可视化配置模型预设、提示词与工具

## 适用场景

- 给 QQ 群搭建带记忆与人设的智能回复机器人
- 通过 Lua 脚本扩展机器人的自定义能力
- 用 Web 后台统一管理多个群聊会话与模型配置
- 让机器人识别群内语音和图片并生成图片

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: 一个基于 Agent 架构的智能 QQ 群聊机器人后端。
> L14: - **Jev 决策与智能回复** - 可选用 Jev 专用结构化决策模型快速判断是否回复，减少高频判断对聊天模型的依赖；低置信度或请求失败时由 Router LLM 兜底，再由 Executor 生成回复与调用工具
> L29: 统一使用 **Docker Compose** 部署，完整步骤见 **部署教程**。

## 星数曲线

```mermaid
xychart-beta
    title "DreamDonghao/insoulforge 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-22", "2026-12-23"]
    y-axis "stars" 56 --> 61
    line [57, 58, 59, 60]
```

2026-11-24 57 → 2026-12-23 60（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `67ff2c021fa4` · [字段定义](../../DATASET.md)*
