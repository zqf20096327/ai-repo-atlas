# NPC-Worldwide/npcpy

⭐ 1,540 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**面向开发者的多模态 LLM、Agent 与知识图谱开发库**

npcpy 是一个 Python 库，为多模态语言模型、Agent 与知识图谱的研发提供基础原语。核心机制包括：NPC/Agent/ToolAgent/CodingAgent 类、NPCArray 多智能体辩论与并行执行、NPC Context-Agent-Tool 数据层、带 sleep/dream 生命周期的知识图谱、.npc/.jinx/team.ctx 文件格式定义团队、MCP server 集成、Flask 服务与流式输出。通过 pip 安装，支持本地（llama.cpp/LM Studio/ollama/omlx）与云端多种 provider，另提供 get_decision_response 返回带概率的类型化决策结果。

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

- 支持本地（llama.cpp/LM Studio/ollama/omlx）与云端 provider 调用 LLM
- NPC/Agent/ToolAgent/CodingAgent 与 NPCArray 多智能体辩论及并行执行
- 知识图谱支持 sleep/dream 生命周期处理
- get_decision_response 返回带置信度与概率的类型化决策

## 适用场景

- 构建多 Agent 团队并编排任务分工
- 用本地 Ollama 模型快速试验 LLM 调用与工具 Agent
- 为研究或应用搭建知识图谱并做增量演化
- 通过 MCP server 为 Agent 接入外部工具与网络服务

## 场景标签

`Agent 框架` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L132: The `Agent` class in `npcpy` comes with a set of default tools (sh, python, edit_file, web_search, etc.)
> L194: ### Knowledge Graph with Sleep/Dream Lifecycle

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1534 --> 1541
    line [1535, 1536, 1538, 1539, 1538, 1539, 1540, 1540]
```

2026-12-04 1,535 → 2027-01-02 1,540（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1a3e86e842fd` · [字段定义](../../DATASET.md)*
