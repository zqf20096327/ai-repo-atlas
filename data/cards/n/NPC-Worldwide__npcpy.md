# NPC-Worldwide/npcpy

⭐ 1,538 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**面向开发者的多模态 LLM/Agent/知识图谱 Python 库**

npcpy 是一个 Python 库，为多模态语言模型、agentic AI 与知识图谱的研发提供基础原语。核心机制包括：NPC 人设定义、支持自定义工具的 Agent/ToolAgent、自动执行代码块的 CodingAgent、多智能体编排（Team/NPCArray）与 .npc/.jinx/team.ctx 文件格式的团队定义，以及带 sleep/dream 生命周期的知识图谱构建。通过统一接口接入本地（llama.cpp、LM Studio、ollama、omlx）与云提供商，支持流式输出、JSON/Pydantic 结构化输出和类型化决策函数，并可作为 Flask 服务与 MCP 客户端/服务器运行。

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

- NPC/Agent/ToolAgent/CodingAgent 多种智能体原语与多智能体 Team 编排
- 统一 provider 接口：本地 llama.cpp/LM Studio/ollama 与云提供商
- 类型化决策模块（choice/noul/score）返回带概率的结构化答案
- MCP 服务器集成与可执行的 .npc/.jinx 团队文件格式

## 适用场景

- 搭建带工具调用的多智能体系统
- 需要类型化决策输出而非纯文本的判定场景
- 构建并演化知识图谱的记忆系统
- 通过 MCP 接入外部工具扩展 NPC 团队

## 场景标签

`Agent 框架` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L131: ### Agent with tools
> L322:  MCP server integration

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 1523 --> 1537
    line [1524, 1526, 1527, 1528, 1530, 1529, 1530, 1532, 1533, 1534, 1535, 1536, 1536]
```

2026-11-08 1,524 → 2026-12-08 1,536（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8339139ccc15` · [字段定义](../../DATASET.md)*
