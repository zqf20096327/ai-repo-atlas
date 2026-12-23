# jzjzzzzzzz/agent-me

⭐ 614 · HTML · MIT · 推送 2026-12-16 · [GitHub](https://github.com/jzjzzzzzzz/agent-me) · [官网](https://jz-ai-chat.com) · 个人维护 · 中文 README

**把个人知识沉淀为可审计的开源 AI 分身系统**

以 FastAPI + React 实现的个人 AI Agent Twin 工程：知识底座为版本受控 Markdown，经确定性检索与 Planner/Researcher/Critic/Writer（可选 Verifier）多角色串行流水线生成带引用的回答；证据不足时拒绝合成。提供公开执行轨迹、版本化评测 fixture 与确定性评测器，默认本地抽取模式无需 API key；可选接入 OpenAI 兼容 provider 处理聊天端点。当前实现为早期受限版本，语义推断与外部工具集成列为未来工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Planner→Researcher→Critic→Writer（可选 Verifier）五阶段流水线，typed Python 契约衔接
- 证据充分性门控：证据不足时固定返回 insufficient-evidence 响应
- 公开执行轨迹与版本化 fixture 的确定性评测（COLLABORATION_EVAL）
- 默认本地模式无需 API key，可选 OpenAI 兼容 provider

## 适用场景

- 构建一份可审检的个人知识型 AI 分身
- 学习多智能体编排与证据校验的工程实现
- 按双语课程从零重建整个系统

## 场景标签

`多智能体` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: Feed it your knowledge, memories, projects, preferences, experiences, and decisions. Agent-Me turns them into an AI 
> L120: The baseline policy executes Planner → Researcher → Critic → Writer. The verified policy adds Verifier as a fifth 
> L182: The default configuration uses local extractive and collaboration modes, so no API key is required. The web contai

## 星数曲线

```mermaid
xychart-beta
    title "jzjzzzzzzz/agent-me 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 587 --> 640
    line [631, 632, 633, 631, 632, 633, 634, 635, 636, 598, 597, 598, 608, 591, 600, 612, 614]
```

2026-11-24 631 → 2026-12-23 614（-17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2d823631efdb` · [字段定义](../../DATASET.md)*
