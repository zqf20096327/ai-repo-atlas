# jzjzzzzzzz/agent-me

⭐ 614 · HTML · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jzjzzzzzzz/agent-me) · [官网](https://jz-ai-chat.com) · 个人维护 · 中文 README

**把你的知识与记忆蒸馏成可审查的开源 AI Agent 孪生**

基于 FastAPI + React 的个人 AI 孪生实现：以版本受控的 Markdown 作为可审查记忆基底，经确定性本地检索、Planner/Researcher/Critic/Writer（可选 Verifier）多阶段流水线生成带引用的回答，证据不足时拒绝合成。执行轨迹、指标与验证结果公开可查，配套版本化测试样本与确定性评估。默认本地模式无需 API key，可选接入 OpenAI 兼容 provider；真实身份数据保存在独立私有工作区。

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

- 版本受控 Markdown 记忆基底 + 确定性本地检索
- Planner/Researcher/Critic/Writer/Verifier 多阶段角色与类型化契约
- 证据不足时拒绝合成并返回固定回复，验证引用路径
- 版本化 fixtures 的确定性评估与公开执行轨迹

## 适用场景

- 构建一个基于自己知识库、可审查其回答依据的个人 AI 孪生
- 学习检索、证据、多智能体编排与验证的工程实现
- 为个人知识问答配置确定性的评估与回归测试

## 场景标签

`多智能体` `RAG` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: Feed it your knowledge, memories, projects, preferences, experiences, and decisions. Agent-Me turns them into an AI 
> L56: Today, the repository provides a runnable FastAPI + React implementation over reviewable Markdown knowledge, with d
> L106: |RAG|Finds relevant personal evidence before answering|Bounded deterministic local retriever|

## 星数曲线

```mermaid
xychart-beta
    title "jzjzzzzzzz/agent-me 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 587 --> 640
    line [632, 633, 631, 632, 633, 634, 635, 636, 598, 597, 598, 608, 591, 600, 612, 614, 614]
```

2026-11-25 632 → 2026-12-24 614（-18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9045b783baa7` · [字段定义](../../DATASET.md)*
