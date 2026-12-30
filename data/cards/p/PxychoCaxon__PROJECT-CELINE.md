# PxychoCaxon/PROJECT-CELINE

⭐ 8 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/PxychoCaxon/PROJECT-CELINE) · 个人维护

**为无人对话时仍持续生活的自主 AI 角色提供认知架构**

CELINE 是一个实验性认知架构，用于构建在无人对话时生命仍在继续的自主 AI 角色。机制包括：带来源的持久记忆与修正机制、时钟独立推进的活动模拟世界（睡眠/阅读/评估）、RSS/Atom 与 YouTube 阅读管线、承诺与日程约束、收件箱对消息的评估与决策生命周期（可延迟或沉默）、基于形状合成的视觉认知输出 Excalidraw/PNG、可选 Discord 语音。Python 实现，使用 PostgreSQL 存储状态，支持自托管。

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

- 带来源与证据的持久记忆：事实、情节、信念分级留存并支持修正
- 独立时钟的模拟世界：活动可中断、可恢复，承诺与日历约束生效
- 消息先经收件箱评估再决策，决策生命周期持久化并可被取消
- 自主阅读管线可处理 RSS/Atom、YouTube 与网页来源

## 适用场景

- 搭建一个在 Discord 上有独立作息和记忆的角色
- 让 AI 角色自主阅读订阅源并积累观点
- 研究具备持久状态与决策记录的认知架构

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # What is CELINE?
> L67: Celine's room belongs to a fictional research program. Its occupants and experimental conditions are defined by the
> L214: Receiving a message does not, by itself, start a conversation. The inbox appraises it using the activity, needs, a

## 星数曲线

```mermaid
xychart-beta
    title "PxychoCaxon/PROJECT-CELINE 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-28 8 → 2026-12-30 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `977e3cfbc742` · [字段定义](../../DATASET.md)*
