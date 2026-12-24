# DreamDonghao/insoulforge

⭐ 60 · C++ · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/DreamDonghao/insoulforge) · 个人维护 · 中文 README

**QQ 群聊 AI 机器人后端：自主对话、长期记忆与人格定制**

基于 OneBot 协议的 AI 聊天机器人后端，通过 agent 处理群聊与私聊：可配置回复时机（自主加入或@触发）、多条消息发送、引用与表情包。支持按提示词设定人格、按群组添加指令与角色图；记录昵称、偏好与近期互动，可接入嵌入模型做长期记忆检索。回复决策、响应生成与记忆维护可分别选择模型并配置备用模型。工具扩展支持 Lua 脚本、HTTP MCP 服务与独立运行的 Activity 服务。部署依赖 Docker Compose、已有 OneBot 服务与模型提供方凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回复决策、响应生成、记忆维护三类模型分别可选并支持备用模型
- Lua 脚本与 HTTP MCP 服务双通道工具扩展
- 可接入嵌入模型按当前话题召回长期记忆
- Web 面板管理人格、群组回复规则与模型配置

## 适用场景

- 给 QQ 群部署一个能自主判断何时发言的聊天机器人
- 为机器人配置专属人格并按群组定制指令
- 让机器人记住群成员的昵称偏好并生成图片/语音内容

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **InSoulForge is an open-source AI chatbot backend built on the OneBot protocol.**
> L7: InSoulForge uses an agent to handle group and private conversations through a OneBot service.
> L29: You’ll need Docker Compose, an existing OneBot service, and credentials for a model provider. Follow the deployment

## 星数曲线

```mermaid
xychart-beta
    title "DreamDonghao/insoulforge 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 56 --> 61
    line [57, 58, 59, 60, 60]
```

2026-11-25 57 → 2026-12-24 60（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1fb885257369` · [字段定义](../../DATASET.md)*
