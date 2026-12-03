# NPC-Worldwide/npcpy

⭐ 1,534 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**面向开发者的多模型 Agent/知识图谱构建 Python 库**

npcpy 是一个 Python 库，为多模态语言模型、Agent 与知识图谱的研发提供基础原语。核心机制包括 NPC 人设定义、带默认工具的 Agent/ToolAgent/CodingAgent、多智能体 NPCArray 辩论与并行执行、基于 .npc/.jinx/team.ctx 文件的团队编排、带睡眠/梦境生命周期的知识图谱，以及 MCP server 集成获取外部工具。支持本地后端（llama.cpp、LM Studio、ollama、omlx）与云提供商，通过 pip 安装，可用 Flask 将 NPC 团队作为服务运行。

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

- 支持本地（llama.cpp/LM Studio/ollama/omlx）与云多提供商 LLM 调用
- Agent/ToolAgent/CodingAgent 与多智能体辩论（NPCArray）
- .npc/.jinx/team.ctx 文件式团队编排，可直接命令行执行
- 知识图谱演化（kg_sleep_process/kg_dream_process）与 MCP server 集成

## 适用场景

- 构建和实验多 Agent 协作流水线
- 为团队定义基于文件的 NPC 人设与可复用 jinx 技能
- 维护随对话演化并定期整合的知识图谱
- 通过 MCP 接入外部工具扩展 Agent 能力

## 场景标签

`多智能体` `知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L12: pip install npcpy
> L131: ### Agent with tools

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 13 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03"]
    y-axis "stars" 1518 --> 1535
    line [1522, 1523, 1519, 1524, 1526, 1527, 1528, 1530, 1529, 1530, 1532, 1533, 1534]
```

2026-10-31 1,522 → 2026-12-03 1,534（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6c8afe08674e` · [字段定义](../../DATASET.md)*
