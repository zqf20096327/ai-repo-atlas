# flamingrickpat/private-machine

⭐ 42 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/flamingrickpat/private-machine) · 个人维护

**本地运行的持久化 AI 陪伴角色认知架构**

一个以认知架构方式实现的持久化 AI 陪伴角色运行时：以多个 agent 模拟情绪、目标、注意力、内省等心智机制，松散借鉴 LIDA 与 MIDDA 相关设计。角色具备持续内部思考、可主动发消息、形成期望与元认知。默认使用 OpenAI 兼容的本地聊天与嵌入端点，需 128K 上下文槽位与四个并发槽。可选通过 Minecraft MCP 提供

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 认知循环：triage、appraisal、codelets、注意力与动作选择
- 持久化情绪向量、记忆整合与元认知反思机制
- 可选 Minecraft 身体，角色可在其中移动、采集与建造
- 提供 memory debugger 与 simulator 用于查看私有思维与自动对话

## 适用场景

- 在本地机器上运行一个有持续记忆的陪伴角色
- 与角色一起玩 Minecraft 作为互动身体
- 用 memory debugger 检查角色的私有思维与记忆记录

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L20: private-machine is a cognitive architecture for a **persistent character** with simulated emotions, goals, hopes, a
> L37: |Chat|**Qwen4** by default. An OpenAI-compatible `/v1/chat/completions` endpoint with **128K context per slot**, im

## 星数曲线

```mermaid
xychart-beta
    title "flamingrickpat/private-machine 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-22"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-11-23 39 → 2026-12-22 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `132b306916e5` · [字段定义](../../DATASET.md)*
