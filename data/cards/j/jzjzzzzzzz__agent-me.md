# jzjzzzzzzz/agent-me

⭐ 635 · HTML · MIT · 推送 2026-12-11 · [GitHub](https://github.com/jzjzzzzzzz/agent-me) · [官网](https://jz-ai-chat.com) · 个人维护 · 中文 README

**把个人知识记忆蒸馏成可审查的 AI Agent 分身**

开源的个人 AI 分身系统：用户提供知识、记忆、决策等 Markdown 语料，系统经可版本控制的记忆层、确定性检索、Planner→Researcher→Critic→Writer（可选 Verifier）多角色流水线，生成带引用来源的回答；证据不足时拒绝合成并返回固定响应，执行过程对外暴露公开 trace。提供 FastAPI + React 实现，附双语文程式化课程。默认本地抽取模式无需 API key；外部 provider 走 OpenAI 兼容接口且仅覆盖聊天端点。自述为朝该目标的早期、刻意受限的实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 版本控制 Markdown 作为可审查记忆基底，回答绑定精确原文摘录
- Planner/Researcher/Critic/Writer/Verifier 多角色与类型化契约，公开执行 trace
- 证据不足时拒绝合成，含 supported/unsupported/adversarial/boundary 用例的确定性评测
- 默认本地抽取与协作模式运行，无需 API key

## 适用场景

- 构建一个能检索并引用我个人知识的可审查 AI 分身
- 学习多 agent 编排、RAG 与证据校验的工程实践
- 在本地无 API key 环境跑通确定性问答与评测

## 场景标签

`多智能体` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: Agent-Me treats a personal AI as a system:
> L48: Today, the repository provides a runnable FastAPI + React implementation over reviewable Markdown knowledge, with d
> L73: Planner, Researcher, Critic, Writer, and optional Verifier roles have separate responsibilities and communicate thr

## 星数曲线

```mermaid
xychart-beta
    title "jzjzzzzzzz/agent-me 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-13"]
    y-axis "stars" 628 --> 636
    line [629, 630, 631, 632, 633, 631, 632, 633, 634, 635, 635]
```

2026-11-14 629 → 2026-12-13 635（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `46eb375b9d3f` · [字段定义](../../DATASET.md)*
