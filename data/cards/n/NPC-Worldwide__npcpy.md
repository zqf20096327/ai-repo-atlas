# NPC-Worldwide/npcpy

⭐ 1,538 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**多模态 LLM、Agent 与知识图谱研发的 Python 库**

提供面向多模态语言模型、Agent 与知识图谱研发的基础原语：NPC 人格定义、Agent/ToolAgent/CodingAgent 类、NPCArray 多智能体辩论与 Team 编排，支持 .npc/.jinx/team.ctx 文件格式与 MCP 服务器接入。LLM 调用支持本地（llama.cpp、LM Studio、ollama、omlx）与云提供商，Decision 模块返回带概率的类型化决策，知识图谱提供 sleep/dream 生命周期函数，可用 Flask 起服务。以 pip 包形式分发。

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

- NPC/Agent/ToolAgent/CodingAgent 多层 Agent 抽象与 Team 编排
- 支持 llama.cpp、LM Studio、ollama、omlx 本地后端及多家云提供商
- .npc/.jinx/team.ctx 文件定义团队，可直接执行，支持 MCP 服务器接入
- Decision 模块返回 choice/noul/score 及置信度的统一结构

## 适用场景

- 构建多智能体团队并编排任务委派
- 用本地模型快速试验带工具调用的 Agent
- 通过 MCP 服务器为团队扩展外部工具能力
- 获取带概率与置信度的结构化决策结果

## 场景标签

`多智能体` `知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L131: ### Agent with tools
> L194: ### Knowledge Graph with Sleep/Dream Lifecycle

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1531 --> 1540
    line [1532, 1533, 1534, 1535, 1536, 1538, 1539, 1538, 1538]
```

2026-12-01 1,532 → 2026-12-30 1,538（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fb943d3b7295` · [字段定义](../../DATASET.md)*
