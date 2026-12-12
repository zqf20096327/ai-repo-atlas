# jzjzzzzzzz/agent-me

⭐ 635 · HTML · MIT · 推送 2026-12-11 · [GitHub](https://github.com/jzjzzzzzzz/agent-me) · [官网](https://jz-ai-chat.com) · 个人维护 · 中文 README

**把个人知识记忆蒸馏成可审查的开源 AI Agent 分身**

开源的个人 AI Twin 系统：用户提供知识、记忆、项目、偏好与决策，系统以版本化 Markdown 为记忆基底，通过 Planner→Researcher→Critic→Writer（可选 Verifier）的多角色顺序推理与确定性本地检索，生成带引用路径校验的答案；证据不足时拒绝合成。提供 FastAPI + React 的可运行实现、公开执行 trace、版本化评估用例，以及双语重建课程。默认本地模式无需 API key；个人真实记忆存放在独立私有工作区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 版本化 Markdown 记忆基底与确定性本地检索
- Planner/Researcher/Critic/Writer/Verifier 多角色顺序推理，typed 契约交接
- 带引用路径校验的 answer 前置检查与公开执行 trace
- 支持/不支持/对抗/边界请求的版本化确定性评估

## 适用场景

- 构建一个基于个人知识与决策记录的 AI 分身
- 学习检索、证据与多智能体验证的工程实践
- 审查每条回答背后的检索与验证过程

## 场景标签

`多智能体` `RAG` `教程课程` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L48: Today, the repository provides a runnable FastAPI + React implementation over reviewable Markdown knowledge, with d
> L73: Planner, Researcher, Critic, Writer, and optional Verifier roles have separate responsibilities and communicate thr
> L98: |RAG|Finds relevant personal evidence before answering|Bounded deterministic local retriever|

## 星数曲线

```mermaid
xychart-beta
    title "jzjzzzzzzz/agent-me 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-12"]
    y-axis "stars" 628 --> 636
    line [629, 630, 631, 632, 633, 631, 632, 633, 634, 635, 635]
```

2026-11-13 629 → 2026-12-12 635（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3d147815e450` · [字段定义](../../DATASET.md)*
