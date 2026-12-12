# HugoXK/lares

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/HugoXK/lares) · 个人维护 · 中文 README

**面向个人用户的 AI 陪伴引擎：因果记忆、持久人格与主动关怀**

Lares 是一个 agent-native 陪伴引擎，将角色的记忆、人格、主动性与安全机制做成独立可测试的组件：带来源、衰减与分支隔离的记忆系统（写管线去重、矛盾偏好覆盖）、编译为 PersonaSpec 的角色卡与确定性 critic、带静默时段与每日上限的主动消息策略。核心零依赖（Python 标准库），HTTP 服务提供 SSE 流式、租户隔离、DSAR 导出删除；模型层可选，兼容 OpenAI 格式端点。当前为 v0.1.0 开发中的参考实现，非成品消费应用，移动客户端在路线图上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 带来源、衰减、分支隔离的记忆系统，回滚不泄漏未来分支内容
- SillyTavern V2/V3 角色卡编译为 PersonaSpec，附确定性人格 critic
- 主动消息策略含 opt-in、静默时段、每日上限与最小间隔约束
- 核心零第三方依赖，本地优先、无遥测，模型可选

## 适用场景

- 构建能长期记住用户故事且不改变性格的 AI 陪伴角色
- 在模型更换或对话回滚后保持角色记忆与人格一致
- 按合规要求实现陪伴类应用的隐私导出删除与安全门控

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L27: Lares is an **agent-native companion engine**. It gives a character the three
> L80:  lock-in. A model is optional.
> L172:  (DeepSeek, vLLM, Ollama); retries and a secondary provider are built in.

## 星数曲线

```mermaid
xychart-beta
    title "HugoXK/lares 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `919475a8e9d7` · [字段定义](../../DATASET.md)*
