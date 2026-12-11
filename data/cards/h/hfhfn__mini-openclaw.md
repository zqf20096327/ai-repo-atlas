# hfhfn/mini-openclaw

⭐ 21 · Python · 推送 2026-02-19 · [GitHub](https://github.com/hfhfn/mini-openclaw) · 个人维护 · 中文 README

**以 OpenClaw 架构为蓝本的 AI Agent 教学研究项目**

为学习与实验目的构建的全栈 AI Agent 系统：实现 3 个渐进复杂度的 agent 引擎（LangGraph 5 节点 StateGraph、create_react_agent 预构建 ReAct、约 100 行无 LangChain 依赖的 Raw Loop）、多层记忆系统（日志→MEMORY.md→RAG）与现代聊天界面，均以可读的教学代码编写。通过研读 OpenClaw 与 nanobot 提炼核心概念后从零重实现，仓库附带 PRD、架构图等参考资料与 65 个测试。前后端分离：FastAPI + Next.js，支持 SSE 流式输出与运行时切换引擎和 LLM provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个可运行切换的 agent 引擎，含约 100 行的无框架 Raw Loop 实现作为教学对照
- 5 节点 StateGraph：retrieve→reason→act→reflect→flush
- 多层记忆：日志自动经 LLM 策展写入 MEMORY.md，RAG 混合 BM25+向量检索
- 6 家 LLM provider 支持热切换，含本地 Ollama

## 适用场景

- 逐引擎研读代码理解 agent 的 ReAct 循环与状态图设计
- 学习多层记忆系统与 RAG 检索的实现方式
- 作为基座实验自定义工具与记忆策略

## 场景标签

`Agent 框架` `RAG` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A hands-on AI Agent teaching and research project — build a phenomenal agent from scratch by studying the OpenClaw
> L7: Mini-OpenClaw is a full-stack AI Agent system built for **learning and experimentation**. It implements 3 progressiv

## 星数曲线

```mermaid
xychart-beta
    title "hfhfn/mini-openclaw 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-06 21 → 2026-12-11 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a2eab086a0e4` · [字段定义](../../DATASET.md)*
