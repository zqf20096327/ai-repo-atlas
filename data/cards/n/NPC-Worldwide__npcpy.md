# NPC-Worldwide/npcpy

⭐ 1,539 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**多模态 LLM、Agent 与知识图谱研发的 Python 库**

npcpy 为多模态语言模型、agentic AI 与知识图谱的研发提供基础原语。核心机制包括：NPC 人设定义、Agent/ToolAgent/CodingAgent 多类智能体、NPCArray 多智能体辩论与并行执行、基于 .npc/.jinx/team.ctx 文件的团队编排、知识图谱的 sleep/dream 生命周期函数，以及通过 get_decision_response 返回带置信度的结构化决策。支持 llama.cpp、LM Studio、ollama、omlx 等本地后端和多家云服务商，提供 Flask 服务化、流式输出与 Pydantic 结构化输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent/ToolAgent/CodingAgent 等多类智能体与 NPCArray 多智能体辩论
- .npc/.jinx/team.ctx 文件格式定义团队，可直接执行
- 知识图谱含 sleep/dream 生命周期处理函数
- 决策模块返回 choice/noul/score 及置信度，各 provider 输出统一结构

## 适用场景

- 构建多智能体团队自动完成研究与报告任务
- 接入本地 ollama/llama.cpp 模型做离线开发实验
- 让 Agent 自动生成并执行代码处理文件与数据
- 为 LLM 输出附加知识图谱记忆与演化机制

## 场景标签

`多智能体` `知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L131: ### Agent with tools

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1527 --> 1540
    line [1528, 1530, 1529, 1530, 1532, 1533, 1534, 1535, 1536, 1538, 1539, 1539]
```

2026-11-13 1,528 → 2026-12-12 1,539（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a9448e04d10b` · [字段定义](../../DATASET.md)*
