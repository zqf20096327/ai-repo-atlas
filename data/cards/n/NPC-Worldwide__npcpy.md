# NPC-Worldwide/npcpy

⭐ 1,539 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**构建多智能体与知识图谱应用的 Python 库**

npcpy 是面向多模态语言模型、智能体与知识图谱研发的 Python 库，提供 NPC/Agent/ToolAgent/CodingAgent 等原语、NPCArray 多智能体辩论、Team 团队编排，以及带睡眠/梦境生命周期的知识图谱模块。通过 .npc/.jinx/team.ctx 文件定义团队与技能，支持 MCP 服务器集成外部工具，提供 Flask 服务化与流式输出。支持本地（llama.cpp/LM Studio/ollama/omlx）与云端多种 provider，另有返回类型化决策结果的 Decision 模块。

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

- NPC/Agent/ToolAgent/CodingAgent 多智能体原语与 Team 编排
- .npc/.jinx/team.ctx 文件定义团队，可直接可执行
- MCP 服务器集成与 Skills 指令化技能机制
- Decision 模块返回带概率与置信度的类型化决策

## 适用场景

- 构建多智能体团队自动完成分析报告类任务
- 给智能体挂载自定义工具或 MCP 服务器扩展能力
- 需要结构化/类型化 LLM 输出而非散文的应用
- 搭建带知识图谱记忆的智能体系统

## 场景标签

`多智能体` `知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L131: ### Agent with tools

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-24"]
    y-axis "stars" 1529 --> 1540
    line [1530, 1532, 1533, 1534, 1535, 1536, 1538, 1539, 1539]
```

2026-11-25 1,530 → 2026-12-24 1,539（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7836d567d15b` · [字段定义](../../DATASET.md)*
