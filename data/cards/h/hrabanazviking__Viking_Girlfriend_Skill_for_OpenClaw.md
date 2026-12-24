# hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw

⭐ 10 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw) · [官网](https://volmarrsheathenism.com/) · 个人维护

**为 OpenClaw 提供本地运行的 AI 陪伴角色技能 Sigrid**

基于 OpenClaw 代理框架的本地 AI 陪伴技能，实现名为 Sigrid 的角色实体。核心为 Ørlög Architecture：多组相交状态机，包括 28 天生理周期引擎、PAD 模型三维情绪向量空间、卢恩/塔罗/易经每日系统、基于系统遥测（CPU/RAM/磁盘）的情绪联动、睡眠期记忆向量化整理，以及分层信任与封锁的安全协议。模型路由经 LiteLLM 在 Gemini API、OpenRouter 与本地 Ollama 间切换 SFW/NSFW。安装以 podman-compose 部署容器并装入技能，README 标注为 Installation Concept 概念方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 天生理周期与 PAD 三维情绪状态机驱动的角色状态
-  arousal gauge 在 SFW/NSFW 模型间动态路由（LiteLLM 网关）
- 睡眠期将日志总结为长期向量嵌入并生成梦境内容
- 情绪与宿主机 CPU/RAM/磁盘遥测联动

## 适用场景

- 在本地 OpenClaw 代理上部署一个有持续状态的陪伴角色
- 在 OpenRouter 云端模型与本地 Ollama 之间按场景切换对话模型
- 研究用状态机架构组织 AI 人格与长期记忆

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: This project is an advanced, locally-hosted AI companion skill for the **OpenClaw** agent framework. It brings to l
> L62: * **Routing**: LiteLLM (Gateway for SFW/NSFW model switching)
> L76: The system is designed to run locally on a high-performance Linux machine (e.g., Pop!_OS) using **Podman** for secu

## 星数曲线

```mermaid
xychart-beta
    title "hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4e97ee04a80a` · [字段定义](../../DATASET.md)*
